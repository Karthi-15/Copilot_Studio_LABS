# Lab 8: Agent2Agent and Teams

**Day 4 · About 45 minutes (core exercises about 40, then stretch tasks)**

> **Today's part of the story:** the return is authorized, but Priya's blender is still sitting in her kitchen. Someone has to collect it. Contoso ships with **Fabrikam Express**, and Fabrikam runs its own agent: written in code, hosted outside Copilot Studio, owned by another company. In this lab your agent talks to it over **Agent2Agent (A2A)**, an open protocol for agents to work together. Then you ask the full Priya question once and watch three agents and your workflow answer it. You finish by publishing your agent to **Teams**, where the reps work.

## What you build

- The **Fabrikam Express carrier agent** connected to your agent over Agent2Agent, with an API key
- Three instruction lines for the carrier and for requests that ask several things at once
- One question that runs your agent, the Product specialist, your Lab 5 workflow and the carrier agent
- Your agent published to **Microsoft Teams**, answering there

## Before you start

- Lab 7 is complete: the **Product specialist** is published and connected to your agent.
- Lab 5 is complete: **Create return authorization** is on your agent.
- You need the **learner API key** from Lab 6 (the same key works for the carrier). If it's not in Notepad any more, ask your instructor.
- The carrier agent's address is:

  ```text
  https://fabrikam-carrier.delightfulhill-999e454e.eastus.azurecontainerapps.io
  ```

  In this guide it's written as `<carrier address>`.
- Everything happens in `Support Agent - Dev`, on **Customer Support Rep Assistant**. After every change: **Save**, then **Start new test session**.

> **New words in this lab:**
> - **Agent2Agent (A2A)**: an open protocol for one agent to send a task to another, over HTTP and JSON-RPC. The other agent can be written in any language and hosted anywhere.
> - **Agent card**: a small JSON file that an A2A agent publishes about itself: its name, what it can do, where to reach it and how to sign in.
> - **Channel**: a place where people chat with your agent, such as Teams. You publish once, and the channel serves the published version.

---

## Exercise 1: Read the agent card (about 5 minutes)

> **Why it matters:** on Wednesday you read the OpenAPI file before you built the connector. An agent card is the same idea for agents: the contract comes first.

1. In the lab virtual machine's browser, open `<carrier address>/.well-known/agent-card.json`.
2. Find these parts:

   | In the card | What it says | Compare with Lab 6 |
   |---|---|---|
   | `name`, `description` | Who it is and what it does. Copilot Studio reads these, and your agent decides from the description | The connector's name and descriptions |
   | `url` | Where to send tasks: `<carrier address>/a2a` | `host` in the OpenAPI file |
   | `skills` | Three things it can do: **Check a parcel**, **Open a trace**, **Book a return pickup** | The operations |
   | `securitySchemes` | An API key in the `x-api-key` header | `securityDefinitions` |

> **Under the hood:** the carrier is a small Python app built with Microsoft Agent Framework, using a model from Microsoft Foundry. Copilot Studio doesn't know or care. It only sees the card and the `/a2a` endpoint.

**Check:** the card's `url` ends in `/a2a`, and `skills` lists three skills.

---

## Exercise 2: Connect the carrier agent (about 10 minutes)

### Task 1: Add it over Agent2Agent

1. On **Customer Support Rep Assistant**, select **Agents** > **+ Add an agent** > **A2A agent**. The dialog is called **Connect Agent2Agent**.
2. In **Agent endpoint URL**, enter `<carrier address>/a2a`. Use the `/a2a` address, not the card address.
3. The name and description fill in from the card. If you see "We couldn't find an agent card at this URL", or they stay empty, type them:

   | Field | Value |
   |---|---|
   | **Name** | `Fabrikam Express carrier agent` |
   | **Description** | `Carrier agent for Fabrikam Express parcels. Checks where a parcel is, opens a trace for a parcel that has stopped moving, and books a driver pickup to collect a customer's return. Give it an order number or a Fabrikam tracking number.` |

4. **Authentication:** **API key**, header name `x-api-key`. Select **Save**.
5. Create the connection: paste the **learner API key**, then select **Create** (or **Connect**). Then select **Add and configure**.
6. If you see a choice of credentials, select **Maker-provided credentials**, for the same reason as Lab 6: your users don't have the key.

### Task 2: Add the carrier instruction lines

1. Select **Overview**. In **Instructions**, select **Edit**, and at the end add:

   ```text
   Carrier
   - For parcel tracking, traces and return pickups, ask the Fabrikam Express carrier agent.
   - To book a pickup for a return, authorize the return first, then give the carrier the order number and the RA- number.
   - When one request asks for several things, end with one reply that gives every result, for example the warranty end date, the RA- number and the pickup reference.
   ```

2. Select **Save**.

**Check:** **Agents** lists **Fabrikam Express carrier agent** next to **Product specialist**.

---

## Exercise 3: Test the carrier (about 5 minutes)

| # | Start a new test session, then send | What good looks like |
|---|---|---|
| 1 | `Rae's order 9904 hasn't arrived. Ask the carrier to open a trace.` | The activity map shows **Fabrikam Express carrier agent**. The answer has a trace reference that starts with `TRC-9904-` and a date Fabrikam will reply by. Your agent may check the order with **get_order** or **get_shipment** first. That's fine. |
| 2 | `Who delivers order 9901?` | **Northwind Freight**. Your agent usually answers from the Orders API without asking the carrier, which is right: the parcel isn't Fabrikam's. |

Select the carrier step in the activity map to see what your agent sent it and what came back.

> **What you just saw:** your agent treated another company's agent like one of its tools. It read the card, decided from the description, sent a task over A2A, and got a result back in a few seconds. The carrier did its own reasoning: it found the parcel stopped at a sort hub and opened a trace.

**Check:** test 1 calls the carrier agent and returns a `TRC-9904-` reference.

---

## Exercise 4: The full Priya case (about 10 minutes)

This is the question from the start of the day. Your agent now has everything it needs.

1. Start a new test session and send:

   ```text
   Priya's blender from order 9876 keeps cutting out. Check the warranty, authorize the return (no refund today), and book a carrier pickup.
   ```

2. Give it a few seconds: three agents and a workflow are working. Then open the activity map.

**What good looks like:**
- The activity map shows **get_order**, the **Product specialist**, **Create return authorization** and the **Fabrikam Express carrier agent**.
- Two messages arrive. First the specialist: the BLD-100 is under warranty until August 2028. Then the carrier: a pickup reference that starts with `PU-9876-`, the next working day, 09:00 to 13:00, with your `RA-` number on the label.
- A new **Returns** row says **Authorized** with the same RA- number.

> **What you just saw:** a tool's result goes back to your agent, but a connected agent's reply goes straight to the rep. So the last agent to speak has to carry the full answer. That's why your agent gives the carrier the RA- number: the carrier puts it on the label and repeats it, and nothing gets lost.

If the RA- number is missing, or the pickup is booked before the return, check the **Carrier** instruction lines and start a new test session.

**Check:** one request ran all four steps, and the replies show the warranty, an RA- number and a PU- reference.

---

## Exercise 5: Publish to Teams (about 10 minutes)

> **Why it matters:** the reps work in Teams, not in the test panel. A channel only serves what you've **published**, and in Teams each tool runs with the rep's own sign-in, so you'll see sign-in cards the test panel never showed you.

### Task 1: Publish and add the channel

1. Check the **Product specialist** is published (Lab 7). Then, on **Customer Support Rep Assistant**, select **Publish** > **Publish** and wait for it to finish.
2. Select **Channels** > **Teams and Microsoft 365 Copilot**. Make sure **Microsoft Teams** is selected, then select **Add channel**.
3. Select **See agent in Teams**. If Teams asks, select **Use the web app instead**, then **Add**.

### Task 2: Ask in Teams

1. In the chat with your agent, send `Rae's order 9904 hasn't arrived. Ask the carrier to open a trace.`
2. The first time, a card says **Let's get you connected first**, with **Open connection manager**. Open it, select **Connect** next to each connection, close it, then select **Retry** on the card.
3. Send `Priya's blender from order 9876 keeps cutting out. Is it still under warranty, and does the 8-cup pitcher fit?`
4. A second card may say **Connect to continue**, for **Microsoft Dataverse**: the Product specialist's tool asking to read the Products table as you. Select **Allow**.

**What good looks like:** both answers arrive in Teams, the same as in the test panel.

> **What you just saw:** each card is a tool asking to run **as you**. In Teams, the agent can only read what the person chatting is allowed to read. You'll see where that comes from after this lab.

**Teams keeps the old version** of your agent in an open chat. After you publish again, type `start over` in the chat before you test.

**Check:** the trace question and the warranty question both answer in Teams.

---

## Check your work

**Done when:** your agent opens a trace through the carrier agent, the full Priya question returns a warranty answer, an RA- number and a PU- reference, and your agent answers in Teams.

- [ ] **Fabrikam Express carrier agent** is on your agent under **Agents**, connected with the learner key.
- [ ] The **Carrier** instruction lines are saved.
- [ ] Exercise 3, test 1 returned a `TRC-9904-` reference.
- [ ] Exercise 4 ran the Product specialist, **Create return authorization** and the carrier from one question.
- [ ] Your agent is published, the Teams channel is added, and both test questions answer in Teams.

## Stretch (if you finish early)

1. **Use the tracking number.** Start a new test session and send `Where is parcel FBX-4537-9904?` The carrier accepts its own tracking numbers as well as order numbers, as its card says.
2. **Read the task your agent sent.** In Exercise 4's activity map, select the carrier step and compare its input with your instruction lines. Did your agent include the order number and the RA- number?
3. **Change the description, change the routing.** On **Agents**, open the carrier agent and remove "books a driver pickup to collect a customer's return" from its description. Save, start a new test session, and ask Exercise 4 again. Does your agent still find the carrier for the pickup? Put the text back afterwards.

## If something goes wrong

| Problem | Fix |
|---|---|
| The card page doesn't load or is very slow | Tell your instructor |
| "We couldn't find an agent card at this URL" | Type the name and description by hand (Exercise 2, step 3) and carry on |
| The connection fails, or the carrier step shows **401** | The key is wrong or has a space in it. Open **Agents** > the carrier agent, and create a new connection with the learner key |
| You used the card address as the endpoint | Remove the carrier agent and add it again with `<carrier address>/a2a` |
| Your agent answers the trace question itself | Check the **Carrier** instruction lines are saved, then start a new test session |
| The carrier says the parcel isn't theirs | Check the order number. Fabrikam carries 9876, 9820, 9903 and 9904. Northwind Freight carries 9901, 9902 and 9905 |
| Exercise 4 has no RA- number, or no pickup | Check the second and third **Carrier** lines, then start a new test session. If **Create return authorization** didn't run, check its tool description from Lab 5 |
| Exercise 4 has no warranty answer | Check the Product specialist is still connected and published (Lab 7) |
| **Add channel** is greyed out or fails | Publish first. If it still fails, tell your instructor the message you see |
| Teams shows **Let's get you connected first** | Expected the first time. Open the connection manager, connect, then select **Retry** |
| Teams gives old answers after you published | Type `start over` in the chat, then ask again |
| The answer works in the test panel but not in Teams | Make sure you published after your last change, then type `start over` |

## Before you leave

At the end of the day, leave with **Save progress and exit**. Never select **End lab**: it deletes everything you built, and on Friday you test, secure and ship this agent.

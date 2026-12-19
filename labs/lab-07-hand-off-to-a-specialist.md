# Lab 7: Hand off to a specialist

**Day 4 · About 45 minutes (core exercises about 40, then stretch tasks)**

> **Today's part of the story:** Priya's blender keeps cutting out. Before the rep promises anything, they need to know: is it still under warranty, and does the 8-cup pitcher she owns fit a replacement? Product facts live in the **Products** table you imported in Lab 4, and they belong to the product team. In this lab you build a second agent, the **Product specialist**, that answers product questions from that table. Then you connect it to your agent, so your agent hands product questions over to it.

## What you build

- A new agent, **Product specialist**, with its own instructions
- A **Dataverse tool** on the specialist that reads the **Products** table
- The specialist published, and connected to **Customer Support Rep Assistant** as a connected agent, with a description
- Two instruction lines that tell your agent when to ask the specialist and what to give it

## Before you start

- Lab 6 is complete: **Contoso Orders MCP** is on your agent, and `Can order 9876 be returned? The blender is defective.` answers through **get_order** and **check_return_eligibility**.
- Lab 4 is complete: your solution has the **Products** table with 6 rows, including **BLD-100**.
- Everything happens in `Support Agent - Dev`. After every change to an agent: **Save**, then **Start new test session**.
- In this lab you work on **two** agents. Check the agent name at the top of the page before each step.

> **New words in this lab:**
> - **Connected agent**: another agent that your agent can hand work to, the way it calls a tool. Your agent is the **main agent**. The other one is the **specialist**.
> - **Agent description**: what the main agent reads to decide whether to hand a question over. It works like a tool's description.
> - **Published version**: the version of an agent that others can use. Saving changes the draft. Only **Publish** changes what other agents see.

---

## Exercise 1: Create the Product specialist (about 8 minutes)

> **Why it matters:** one agent that does everything gets harder to steer with every tool you add. A specialist has one job, its own instructions and its own data. Another team can own it and change it without touching your agent, as long as its description stays true.

### Task 1: Create a blank agent

1. In Copilot Studio, in the left navigation, select **Agents**, then **Create blank agent**.
2. Name it `Product specialist`.
3. Select **Advanced settings** and check that **Solution** shows **Customer Support Rep Assistant**. On Friday the whole solution moves to Test, so the specialist must be in it.
4. Select **Create** and wait for the agent's **Overview** page.

### Task 2: Add a description and instructions

1. In the **Details** section, select **Edit**. In **Description**, enter:

   ```text
   Answers product questions for a SKU or product name: warranty length, wattage and which accessories fit.
   ```

2. Select **Save**.
3. In the **Instructions** section, select **Edit**, paste the following, then select **Save**:

   ```text
   You are the product specialist for the support team. You answer questions about Contoso products: warranty length, wattage, category and which accessories fit.
   Look the product up in the Products table every time. Never guess.
   If you're asked only about orders, returns, refunds or shipping, say that's outside your area. If a question mixes those with a product question, answer only the product part and don't mention the rest.
   Reply in 1 to 3 short sentences.
   ```

> **Under the hood:** the last two lines matter later. The specialist's reply goes straight to the rep, as its own message. If it commented on returns or shipping, the rep would get two agents talking over each other.

**Check:** the **Overview** page shows the name **Product specialist**, the description and the instructions.

---

## Exercise 2: Give it the Products table (about 12 minutes)

> **Why it matters:** the specialist reads the table through a **tool**, not as knowledge. A tool returns the exact rows straight away. Knowledge is better for searching long text, and a new Dataverse knowledge source can take a while before it starts answering.

### Task 1: Add the Dataverse tool

1. On the **Product specialist**, select **Tools** > **+ Add a tool**.
2. Search for `Dataverse` and select **List rows from selected environment** (connector **Microsoft Dataverse**).
3. If you're asked for a connection, sign in with your lab credentials. Then select **Add** (or **Add and configure**).

### Task 2: Point it at your table

1. Open **List rows from selected environment** from **Tools**.
2. Under **Inputs**, set:

   | Input | Fill using | Value |
   |---|---|---|
   | **Environment** | **Custom value** | **(Current)**, at the top of the list |
   | **Table name** | **Custom value** | **Products** |

3. Replace the **Description** with:

   ```text
   Contoso product catalog, one row per SKU: product name, category, wattage, warranty length in months, and compatibility notes (which accessories fit). Use it for any question about a product's warranty, power or compatibility.
   ```

4. Leave the credentials on **End user credentials**. In the test panel you are both the maker and the user, so it works as you.
5. Select **Save**.

> **Why (Current) and not `Support Agent - Dev`:** both work today. But on Friday this agent moves to a Test environment. A named environment is a hard-coded connection string: the Test copy would answer correctly and quietly keep reading **Dev's** table. **(Current)** means "the environment I'm running in", so each copy reads its own data.

### Task 3: Test the specialist on its own

1. On the **Product specialist**, start a new test session and send `What's the warranty on the BLD-100?`
2. Open the **activity map** and select **List rows from selected environment**. Under **Inputs**, **Environment** shows `current`.

**Check:** the answer says **24 months**, and the activity map shows the Dataverse tool with **Environment** `current`.

---

## Exercise 3: Let other agents use it, then publish (about 3 minutes)

1. On the **Product specialist**, select **Settings**. Check that **Let other agents connect to and use this one** is on (it's on by default). Close **Settings**.
2. Select **Publish**, then **Publish** again in the dialog. Wait for the message that it's published.

> **Why it matters:** a main agent uses the **published** version of a connected agent, never its draft. Change the specialist and save it, and your agent sees nothing until you publish. That's what lets another team work on their agent without breaking yours. You'll prove it in Stretch 1.

**Check:** the top of the specialist's page shows a **Published** date.

---

## Exercise 4: Connect it to your agent (about 10 minutes)

### Task 1: Add the connected agent

1. Open your main agent, **Customer Support Rep Assistant**.
2. Select **Agents** > **+ Add an agent**. Under **Select an agent in your environment**, select **Product specialist**.
3. In **Description**, replace the text with:

   ```text
   Answers product questions for a SKU or product name: warranty length, wattage and which accessories fit. Use it for any warranty or compatibility question. Don't use it for orders, returns, refunds or shipping.
   ```

4. Leave **Pass conversation history to this agent** ticked.
5. Select **Add and configure** (or **Add**).

> **What you see:** below the description, **Agent details** shows the specialist's own description and instructions, read-only. Your main agent decides from the **Description** box you just wrote. The last sentence, what **not** to use it for, matters as much as the first: your agent also has order tools that can look up products.

### Task 2: Add two instruction lines

1. Select **Overview**. In **Instructions**, select **Edit**, and at the end add:

   ```text
   Product specialist
   - For warranty length, wattage or accessory questions, ask the Product specialist. Don't answer them from the order tools.
   - If the question is about an order, call get_order first and give the specialist the product SKU and the order date.
   ```

2. Select **Save**.

> **Why the second line:** the specialist only knows products. It can't look up an order. If your agent passes on "Priya's blender", the specialist doesn't know which model or when she bought it. Your agent gets both from the order first, then asks a precise question.

**Check:** **Agents** lists **Product specialist**, and the **Product specialist** instruction lines are saved.

---

## Exercise 5: Test the hand-off (about 7 minutes)

| # | On **Customer Support Rep Assistant**, start a new test session, then send | What good looks like |
|---|---|---|
| 1 | `Priya's blender from order 9876 keeps cutting out. Is it still under warranty, and does the 8-cup pitcher fit?` | The activity map shows **get_order**, then **Product specialist**. The answer: the **BLD-100** has a **24-month** warranty, bought in August 2026, so it's covered until August 2028, and the 8-cup pitcher fits. |
| 2 | `What's the status of order 9876?` | Your agent answers by itself with **get_order**. No **Product specialist** in the activity map. |

Select the **Product specialist** step in the activity map to see the question your agent sent it.

**If test 1 answers from `get_product` instead of the specialist:** the **Contoso Orders MCP** tool can look up products too. Open **Tools** > **Contoso Orders MCP**, turn off **get_product**, select **Save**, and test again. Two tools that do the same job confuse the main agent, the same lesson as Lab 6.

> **What you just saw:** the specialist's answer arrived as **its own message**. A tool's result goes back to your agent, which then writes the reply. A connected agent's reply goes straight to the rep. In Lab 8 a third agent joins, and that difference decides who must say what.

**Check:** test 1 calls the **Product specialist** and says 24 months, and test 2 doesn't call it.

---

## Check your work

**Done when:** your agent hands Priya's warranty question to the **Product specialist**, the answer says 24 months, and a plain order question doesn't reach the specialist.

- [ ] **Product specialist** exists in your solution, with the description and instructions from Exercise 1.
- [ ] Its **List rows from selected environment** tool uses **(Current)** and **Products**.
- [ ] The specialist is **published**.
- [ ] **Customer Support Rep Assistant** lists it under **Agents**, with the description from Exercise 4.
- [ ] The **Product specialist** instruction lines are saved.
- [ ] Exercise 5, test 1 shows **Product specialist** in the activity map.

## Stretch (if you finish early)

1. **Prove that publish is the release.** On the **Product specialist**, add a line to its instructions: `Start every reply with "Specialist:".` Select **Save**, but don't publish. On your main agent, start a new test session and run Exercise 5, test 1 again. No "Specialist:". Now publish the specialist and run it again. Then remove the line and publish once more.
2. **Ask the specialist about an order.** On the **Product specialist**, start a new test session and send `Is the blender on order 9876 still under warranty?` It can't look up orders, so it should say that's outside its area or ask for the product and purchase date. That's why your agent calls **get_order** first.
3. **See it in the package.** Open **Solutions** > **Customer Support Rep Assistant** > **Objects** > **Agents**. Both agents are there. On Friday they move to Test together.

## If something goes wrong

| Problem | Fix |
|---|---|
| **Solution** under **Advanced settings** isn't **Customer Support Rep Assistant** | Select it from the list before you select **Create**. If the agent is already created, add it later: **Solutions** > your solution > **Add existing** > **Agent** |
| **(Current)** isn't in the **Environment** list | Check **Fill using** is **Custom value**. If it's still missing, pick `Support Agent - Dev` and tell your instructor |
| **Products** isn't in the **Table name** list | Check the environment picker shows `Support Agent - Dev`, and that **Products** is in your solution (Lab 4, Exercise 1) |
| The specialist says it can't find the product | Open the activity map: did it call the Dataverse tool? If not, check the tool's description is saved, then start a new test session |
| **Product specialist** isn't offered under **Select an agent in your environment** | Publish the specialist and check **Let other agents connect to and use this one** is on. Then try again |
| An error mentions **ConnectedAgentBotNotPublished** | The specialist isn't published. Publish it, then start a new test session |
| Your agent answers the warranty itself, without the specialist | Check the connected agent's description and the instruction lines are saved. If **get_product** answered, turn it off (Exercise 5) |
| The specialist says it doesn't know the model or the purchase date | Your agent didn't call **get_order** first. Check the second **Product specialist** instruction line, then start a new test session |
| The specialist also talks about returns or refunds | Check the "answer only the product part" line in its instructions, then **publish** the specialist again |
| You changed the specialist and nothing changed | Publish the specialist. Your agent only uses its published version |

## Before you leave

Keep the lab open: Lab 8 adds a third agent after the break. If you need to stop, use **Save progress and exit**. Never select **End lab**: it deletes everything you built.

# Lab 5: Workflows as tools

**Day 3 · About 45 minutes (core exercises about 40, then stretch tasks)**

> **Today's part of the story:** yesterday your agent learned to answer: a rep asks about order 9876 and gets a real status with a source. Today it learns to **do** something. Priya wants to return her blender. By the end of this lab, the rep asks once, and the agent creates the return, emails Priya and hands the rep a reference number.

## What you build

- An **agent flow** called **Create return authorization**, with four inputs and two outputs
- A step that writes a row to your **Returns** table, and a step that emails the customer
- The flow attached to your agent as a tool, with a description and two instruction lines
- A test that runs the whole thing from one chat message, then a look at the **run history** to see exactly what happened

## Before you start

- Lab 4 is complete. Your solution has the **Returns** table, and it's still empty. **Orders** has order **9876** for `priya@contoso.com`.
- If you built Lab 4's Stretch 1 (the SharePoint site), test it now, as Lab 4 says: start a new test session and ask `Does a $129.99 refund need approval?`
- The first time you use a connector in this environment (**Microsoft Dataverse**, **Office 365 Outlook**), you're asked to sign in or create a connection. Sign in with your lab credentials. This happens once per connector.
- The confirmation email goes to `priya@contoso.com`, a sample address with no real mailbox. You prove the email was sent from the flow's **run history** and your **Sent items**. If a "delivery failed" message arrives in your inbox, that's expected.
- After every change to the agent: select **Save**, then **Start new test session** before you test.

> **New words in this lab** (you'll see each one as you build):
> - **Agent flow**: a workflow your agent can call as a tool. It runs the same steps in the same order every time.
> - **Trigger**: the first step. It starts the flow. Here it's **When an agent calls the flow**.
> - **Action**: any other step, for example "add a row" or "send an email".
> - **Connector**: a ready-made wrapper around a service's API (Dataverse, Outlook). Each action comes from a connector.
> - **Dynamic content**: a value from an earlier step that you insert into a later one.

---

## Exercise 1: Create the flow and its inputs (about 10 minutes)

> **Why it matters:** an agent flow works like a function. Inputs come in, steps run in order, outputs go back. The agent decides **when** to call it. The flow decides **how** the work is done, the same way every time.

### Task 1: Create the agent flow

1. In Copilot Studio, open your agent, **Customer Support Rep Assistant**.
2. Select **Tools**, then **+ Add a tool**.
3. Under **Create new**, select **Agent flow**.

   If you also see a **Workflow** option, don't use it. Workflows are the new flow type for agents built in the new experience. Your agent uses topics (the standard experience), so it uses agent flows. Same idea: a trigger, steps and a reply.

4. The flow designer opens with two steps already in place:
   - the trigger **When an agent calls the flow**
   - the action **Respond to the agent**
5. Select the flow's name at the top of the designer and rename it `Create return authorization`.

> **Under the hood:** this is the Power Automate designer, running inside Copilot Studio. The flow is stored in Dataverse, in your solution, so it moves to Test with your agent on Friday.

### Task 2: Add the inputs

1. Select the trigger **When an agent calls the flow**.
2. Select **+ Add an input**, then **Text**.
3. Replace **Input** with the name, and replace the description placeholder with the description.
4. Repeat for all four inputs:

   | Name | Description |
   |---|---|
   | `customerEmail` | The customer's email address, taken from the ticket or the rep's chat. |
   | `orderId` | The order ID the return applies to. |
   | `reason` | The customer's stated reason for the return. |
   | `condition` | Physical condition of the item, for example unopened, opened or defective. |

Leave all four as required (the default). Type the names exactly as shown: the later steps and the test use them.

> **Why it matters:** the orchestrator reads these names and descriptions to fill the inputs from the chat. They do the same job as the parameter descriptions in an OpenAPI file. A vague description means a wrong or empty value.

**Check:** the trigger shows four **Text** inputs: `customerEmail`, `orderId`, `reason` and `condition`.

---

## Exercise 2: Write the return and email the customer (about 15 minutes)

> **Why it matters:** this is where the flow **does** something. Each step can use the values that came before it. The trigger's inputs, and every output of an earlier step, show up in the **dynamic content** list for the steps after it. That's how data moves from step to step.

> **How to read this exercise:**
> - **Type** means type the text yourself.
> - **Pick** means insert the value from the dynamic content list: select the field, then the **lightning** icon (Insert dynamic content), then the value.
> - **Expression** means a small formula: select the field, then the **fx** icon (Insert expression), paste the formula and select **Add**.
>
> Never type a `+` sign to join text and a picked value. They just sit side by side in the box.

### Task 1: Add the Returns row

1. Between the trigger and **Respond to the agent**, select **+** (Insert a new action).
2. Search for `Dataverse` and select **Microsoft Dataverse** > **Add a new row**. If you're asked to create a connection, sign in with your lab credentials.
3. In **Table name**, select **Returns**.
4. Fill in the columns. If a column isn't shown, open **Advanced parameters** and select **Show all**.

   | Column | Value |
   |---|---|
   | **Authorization number** | Expression: `concat('RA-', formatDateTime(utcNow(), 'yyyyMMddHHmmss'))` |
   | **Customer email** | Pick `customerEmail` |
   | **Order ID** | Pick `orderId` |
   | **Reason** | Pick `reason` |
   | **Condition** | Pick `condition` |
   | **Status** | Type `Authorized`. If **Status** shows a list, select **Authorized** |
   | **Expected refund** | Type `0` |

   Leave **Approved by** empty. A supervisor fills it later, when a refund is approved.

> **Under the hood:** the expression builds a reference number from the current time, for example `RA-20270106093012`. Expressions use the workflow definition language, the same one you'll see in the code view in Stretch 2.

### Task 2: Send the confirmation email

1. Below **Add a new row**, select **+** and search for `Outlook`. Select **Office 365 Outlook** > **Send an email (V2)**. Create the connection if asked.
2. Fill in:

   | Field | Value |
   |---|---|
   | **To** | Pick `customerEmail`. Never type an address here |
   | **Subject** | Type `Return authorized: `, then pick **Authorization number** (under **Add a new row**) |
   | **Body** | Type `Your return for order `, pick **Order ID**, type ` is authorized. Reference: `, pick **Authorization number**, type `. Reason: `, pick **Reason**, type `.` |

   For the body, pick the values listed under **Add a new row**, not the trigger inputs. That way the email shows exactly what was saved.

> **Why it matters:** **To** is dynamic, so the same flow works for every customer. The address comes from the conversation, and the agent takes it from the order record. A typed address would send every customer's email to one person.

### Task 3: Return the outputs to the agent

1. Select **Respond to the agent**.
2. Select **+ Add an output** and add two outputs:

   | Type | Name | Value |
   |---|---|---|
   | **Text** | `authorizationNumber` | Pick **Authorization number** (under **Add a new row**) |
   | **Number** | `expectedRefund` | Pick **Expected refund** (under **Add a new row**) |

`expectedRefund` is always 0 here, because the refund isn't decided yet. In the demo after this lab you'll see the refund approval that sets it.

### Task 4: Save and publish

1. Select **Save**. Fix anything the designer flags.
2. Select **Publish** and wait for the confirmation.

> **Why it matters:** your agent can only call a **published** flow. A saved draft doesn't appear in the tool list.

**Check:** in Copilot Studio, select **Flows** in the left navigation. **Create return authorization** is listed as published.

---

## Exercise 3: Attach the flow to your agent (about 7 minutes)

### Task 1: Add the tool and describe it

1. Go back to your agent (**Agents** > **Customer Support Rep Assistant**) and select **Tools**.
2. If **Create return authorization** is already listed (you created it from this page), open it. If it isn't, select **+ Add a tool** > **Flow**, select **Create return authorization** and add it.
3. In **Description**, enter:

   ```text
   Creates a return authorization for a customer's order, sends the customer a confirmation email, and returns the authorization number. Call this when the rep asks to start or authorize a return.
   ```

4. Look at the inputs: the four inputs from your trigger are listed, each filled by the AI from the conversation.
5. Select **Save**.

> **Why it matters:** the orchestrator picks a tool by its name and description, the same way it picks a topic. The description says what the tool does **and** when to call it.

### Task 2: Add two instruction lines

1. Select **Overview**. In **Instructions**, select **Edit**.
2. At the end of the instructions, add:

   ```text
   Returns
   - To start a return, call Create return authorization and give the rep the RA- number it returns. Take the customer's email from the order record. If you can't find it, ask the rep.
   - Create return authorization always returns expectedRefund 0, because the refund isn't decided yet. Don't call it the refund amount.
   ```

3. Select **Save**.

> **Why it matters:** the description says when the tool **can** be used. The instructions say how the agent **should** behave around it. Without the second line, the agent may tell the rep that Priya gets a refund of 0 USD.

**Check:** **Tools** lists **Create return authorization** with your description.

---

## Exercise 4: Test it and read the run history (about 8 minutes)

### Task 1: Run the return from the chat

1. Select **Start new test session**.
2. Send:

   ```text
   Priya on order 9876 says the blender is defective and wants to return it. Please authorize the return.
   ```

3. If the agent asks for the customer's email, reply `priya@contoso.com`. That's the orchestrator asking for a required input it couldn't fill. Note whether it asked.
4. Open the **activity map**. Select the **Create return authorization** step and look at the four values the agent passed in.

**What good looks like:** the reply has an authorization number that starts with `RA-`. The activity map shows **Create return authorization** with `customerEmail` `priya@contoso.com`, `orderId` `9876`, a reason and a condition taken from your message.

### Task 2: Check the three places the flow touched

1. **The run history.** In Copilot Studio, select **Flows** > **Create return authorization** > **Activity**. Open the latest run. Every step has a green tick. Select each step to see its inputs and outputs:
   - **When an agent calls the flow**: the four values the agent passed in
   - **Add a new row**: the exact row written to Dataverse
   - **Send an email (V2)**: **To** is `priya@contoso.com`
   - **Respond to the agent**: the outputs sent back
2. **The Returns table.** Open your solution > **Tables** > **Returns** and look at its rows (refresh if it's empty). There's one row, **Status** **Authorized**, with the same RA number.
3. **The email.** Open Outlook (https://outlook.office.com) with your lab account. **Sent items** has **Return authorized: RA-…**. A "delivery failed" message may arrive in your inbox, because the sample customer has no mailbox. That's expected.

> **What you just saw:** one chat message ran a fixed, three-step process, and the same RA number appears in the chat reply, the Dataverse row, the email subject and the flow's outputs. The run history is where you answer "what exactly did the agent do?". It's the first place to look when something goes wrong.

**Check:** the reply has an RA- number, a new **Returns** row says **Authorized**, and the run history shows **Send an email (V2)** succeeded with **To** `priya@contoso.com`.

---

## Check your work

**Done when:** your agent replies with an RA- number, a new **Returns** row says **Authorized**, and the run history shows the email sent to `priya@contoso.com`.

- [ ] **Create return authorization** has four Text inputs, an **Add a new row** step, a **Send an email (V2)** step and two outputs.
- [ ] The flow is published, and **Tools** on your agent lists it with a description.
- [ ] The two **Returns** instruction lines are saved.
- [ ] The test created a row, and the run history shows every step with a green tick.

## Stretch (if you finish early)

1. **A missing input.** Start a new test session and send `Please start a return for a customer. No order number yet.` Does the agent ask for the order number, or call the flow anyway? Check **Activity** for a new run. Both are useful to see: the run history tells you whether the agent or the flow caught the gap.
2. **Read the code behind the designer.** Open the flow, select **Respond to the agent**, and open its **Code view**. You'll see the value as an expression, for example `outputs('Add_a_new_row')?['body/sup_authorizationnumber']`. Every picked value is one of these. This is the workflow definition language, and your team can read and compare it like any other code.
3. **Change the email, watch it flow through.** Edit the body of **Send an email (V2)** to add the condition: type ` Condition: ` and pick **Condition**. Save and publish, start a new test session and run the test again. Check the new email in **Sent items**.

## If something goes wrong

| Problem | Fix |
|---|---|
| **Agent flow** isn't offered under **+ Add a tool** | Check you're in `Support Agent - Dev` and on your agent's **Tools** page. Look under **Create new** |
| **Returns** isn't in the **Table name** list | Check the environment picker shows `Support Agent - Dev`. If it does, check **Returns** is in your solution (Lab 4, Exercise 1) |
| A column isn't shown in **Add a new row** | Open **Advanced parameters** and select **Show all** |
| The RA number shows the formula as text | You typed it into the field. Delete it, then use the **fx** icon and paste it there |
| **Publish** fails or the designer shows an error | Open the step with the red mark. Usually a required field is empty or a value was typed where it should be picked |
| The flow isn't in the tool list | Publish it. The first step must be **When an agent calls the flow** and the last **Respond to the agent** |
| The agent answers without calling the flow | Check the tool's description and the instruction lines are saved, then start a new test session |
| The agent says it can't do returns, or the Fallback topic runs | Start a new test session. If it still happens, check the tool is in **Tools** and the flow is published |
| The reply has an error and the run failed at **Add a new row** | Open the run and read the error. Usually **Expected refund** has text in it, or **Status** has a value that isn't in its list |
| **Send an email (V2)** failed with a connection error | Open the step, fix or recreate the **Office 365 Outlook** connection, save and publish again |
| A "delivery failed" email arrives | Expected. `priya@contoso.com` is a sample address. The run history and **Sent items** prove the email went out |

## Before you leave

Keep the lab open: Lab 6 adds a real API to the same agent after the break. If you need to stop, use **Save progress and exit**. Never select **End lab**: it deletes everything you built.

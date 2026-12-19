# Lab 3: Prompts and grounding

**Day 2 · About 50 minutes (core exercises about 35-40, then stretch tasks)**

> **Today's part of the story:** Priya's ticket raises policy questions: can she return the blender, and what happens next? The agent must answer those from company policy, not from what the model happens to know. And when a new customer message lands, the rep wants it sorted in seconds: category, order, urgency. That's this lab.

## What you build

- The **Contoso Customer Support FAQ** as a knowledge source, with answers that cite it
- **Grounding settings** that stop the agent from answering when its sources don't cover the question
- A **Ticket triage** prompt tool that turns a customer message into JSON (JavaScript Object Notation) with a fixed format
- A test that shows the triage result, field by field, on the activity map

## Before you start

- Labs 1 and 2 are complete: `Support Agent - Dev` is selected and the **Customer Support Rep Assistant** agent is open.
- After every change: select **Save**, then **Start new test session** before you test. Changes only apply to new sessions.

---

## Exercise 1: Add the FAQ as knowledge (about 5 minutes)

> **Do this first.** The file takes a few minutes to be ready. You work on the next exercise while it processes.

### Task 1: Download the FAQ file

1. In the virtual machine's browser, open this repo, then the **files** folder.
2. Open [Contoso Customer Support FAQ.txt](../files/Contoso%20Customer%20Support%20FAQ.txt) and download it.
3. If the file opens as text in the browser instead, press **Ctrl+S** and save it to your **Downloads** folder.
4. Keep the file name as it is. The agent shows it in its citations.

### Task 2: Upload it to the agent

1. On the agent, select **Knowledge**, then **Add knowledge**.
2. Select **Upload file**.
3. Browse to your **Downloads** folder and select **Contoso Customer Support FAQ.txt**.
4. In **Description**, enter:

   ```text
   Company policy for shipping, returns and refunds, warranty, account and access, and order status meanings. Use for any policy question.
   ```

5. Select **Add to agent**.

The file appears on the **Knowledge** page with the status **In progress**. Go on to Exercise 2. You come back when it shows **Ready**.

> **Under the hood:** an uploaded file is stored in Dataverse, in your environment, and travels with your solution when you move it to Test on Friday. Copilot Studio splits it into passages and indexes them for search. Every user of the agent can get answers from it: there's no per-user permission on an uploaded file. Files can be up to 512 MB each. Encrypted files and files with a sensitivity label aren't supported.

**Check:** the **Knowledge** page lists **Contoso Customer Support FAQ.txt**.

---

## Exercise 2: Grounding settings (about 10 minutes)

> **Why it matters:** these two switches decide what the agent may do when your sources don't have the answer. With both off, the agent answers from your knowledge and tools, or says it can't help. Policy answers are where a confident guess does the most damage.

### Task 1: Turn both switches off

1. Select **Settings** (top right), then **Generative AI**.
2. Scroll down to the **Knowledge** section.
3. Turn **Allow ungrounded responses** **Off**. On some screens this switch is called **Use general knowledge**.
4. Turn **Use information from the Web** **Off**.
5. Select **Save** if you changed anything, then close **Settings**.

> **Under the hood:**
> - **Allow ungrounded responses** off: if a turn used no knowledge source and no tool, the orchestrator doesn't let the model answer from its own training. The **Fallback** topic runs instead. This isn't a guarantee that no general knowledge gets in: the model still writes the answer, so it can colour the wording. Your instructions from Lab 1 ("Do not invent...") cover that side.
> - **Use information from the Web** on would let the agent search the public web through Bing. Answers would then cite other companies' websites, not your policy.

### Task 2: Test an answer the FAQ covers

1. On the **Knowledge** page, check that the FAQ shows **Ready**. If it's still **In progress**, do Exercise 3 first and come back.
2. In the **Test** panel, select **Start new test session**.
3. Send:

   ```text
   What items can't be returned?
   ```

4. Check the answer: perishables, personalized items and gift cards, with a citation to **Contoso Customer Support FAQ.txt**.
5. Select the citation and check it opens the FAQ text.

### Task 3: Test a question the FAQ can't answer

1. Select **Start new test session**.
2. Send:

   ```text
   Do we price-match?
   ```

3. Check that the agent declines, for example "I'm not sure how to help with that". It must not describe a price-match policy.
4. Open the **activity map** from the top of the test panel. Look at the steps: the agent searched the FAQ, found nothing, and didn't answer.

> **What you just saw:** the FAQ says nothing about price matching, so the right answer is "I don't know". In Stretch 1 you turn each switch on and watch what the agent says instead.

**Check:** the returns answer cites the FAQ, and the price-match question is declined.

---

## Exercise 3: Build the Ticket triage prompt (about 15 minutes)

> **Why it matters:** a prompt tool is a function backed by one model call: named inputs in, a fixed instruction, a typed result out. With **JSON** output and a custom format, the result is an object with known fields, not free text. The orchestrator reads it field by field, and on Wednesday a workflow can too.

### Task 1: Create the prompt

1. On the agent, select **Tools**, then **Add a tool**.
2. Select **New tool**, then **Prompt**.
3. Select the prompt's name at the top and change it to `Ticket triage`.

### Task 2: Write the instructions and add the input

1. In the instructions box, delete any sample text and paste:

   ```text
   You triage customer support messages for Contoso.

   Read the customer message and return:
   - category: one of Defect, Delivery, Return, Billing, Other
   - order_number: the order number if the message gives one, otherwise null
   - sku: the product SKU if the message gives one, otherwise null
   - sentiment: positive, neutral or negative
   - urgency: low, medium or high. Use high if the customer is angry, mentions safety, or has contacted us before about the same problem.
   - summary: one sentence for the support rep

   Only use what the message says. Don't guess an order number or SKU.
   Don't include JSON markdown in your answer.

   Customer message: [CustomerMessage]
   ```

2. Delete the placeholder `[CustomerMessage]` at the end, and leave the cursor there.
3. Select **Add content**, then **Text**.
4. Name the input `CustomerMessage`.
5. In **Sample data**, paste:

   ```text
   Hi, this is Priya. My BLD-100 blender from order 9876 keeps cutting out after a few minutes. This is the second time I'm writing about it and I'm getting really frustrated. I want a replacement.
   ```

6. Select **Close**. The input now shows as a token at the end of the instructions.

> **Under the hood:** SKU means stock keeping unit, the product code such as BLD-100. The line "Don't include JSON markdown" matters: without it, the model can wrap its answer in a code fence, and the result can't be read as JSON.

### Task 3: Set JSON output with a custom format

1. At the top right of the prompt editor, change the output from **Text** to **JSON**.
2. Select **Test**. The response panel shows a JSON object built from Priya's sample message.
3. Select the settings icon next to **Output: JSON**.
4. Select **Custom** and paste this example of the result you want:

   ```json
   {"category": "Defect", "order_number": "9876", "sku": "BLD-100", "sentiment": "negative", "urgency": "high", "summary": "Priya's BLD-100 blender from order 9876 keeps cutting out; she has written before and wants a replacement."}
   ```

5. Select **Apply**, then **Test**.
6. Check the response has exactly the six fields of your example.
7. Select **Save custom**.
8. Select the schema view (**</>**) and look at the schema Copilot Studio built from your example: six fields, each with a type.

> **Under the hood:** your example becomes a JSON schema, the same kind of contract as a function's return type. After you save the format, you can't edit it in place, so get the example right first.

### Task 4: Save the prompt and describe the tool

1. Select **Save**.
2. On the tool's details page, in **Description**, enter:

   ```text
   Classifies a customer's support message: category, order number, SKU, sentiment, urgency and a one-line summary. Use when the rep pastes a customer message and asks to triage it.
   ```

3. Under **Inputs**, select **CustomerMessage** and enter this description: `The customer's message, exactly as the rep pasted it`.
4. Select **Save**.

> **Why it matters:** the orchestrator decides when to call **Ticket triage** from the tool's description, and fills **CustomerMessage** from the conversation using the input's name and description. It's the same contract you wrote for topic inputs in Lab 2.

**Check:** **Tools** lists **Ticket triage**, and its output is **JSON**.

---

## Exercise 4: Test the triage (about 7 minutes)

> **Why it matters:** a chat reply is the agent's summary of what happened. The activity map shows what really ran: which tool, with what input, and what came back.

1. Select **Start new test session**.
2. Send this message. Start it with the words **Triage this message:**, so the agent knows you want a triage and not an answer to the customer's question.

   ```text
   Triage this message: My toaster from order 9903 arrived with a cracked lid. Not urgent, just let me know what to do.
   ```

3. Open the **activity map** and select the **Ticket triage** step.
4. Read its input and output:

   | Field | What good looks like |
   |---|---|
   | Input `CustomerMessage` | The customer's words, without "Triage this message:" |
   | `category` | **Delivery** or **Defect** |
   | `order_number` | **9903** |
   | `sku` | **null**: the message gives no SKU, so the prompt doesn't guess one |
   | `sentiment` | **neutral** |
   | `urgency` | **low** |

5. Read the chat reply. It's in plain words, not JSON. That's expected: by default the agent reads the tool's output and writes its own reply. It may also search the FAQ for the returns policy.
6. Select **Start new test session** and triage Priya's message:

   ```text
   Triage this message: Hi, this is Priya. My BLD-100 blender from order 9876 keeps cutting out after a few minutes. This is the second time I'm writing about it and I'm getting really frustrated. I want a replacement.
   ```

7. In the activity map, check that **urgency** is **high** and **sku** is **BLD-100**. The prompt read "second time" and "really frustrated" as the rule for high urgency.

> **Under the hood:** the prompt runs on its own model, set in the prompt editor. That's separate from the agent's main model on the **Overview** page, which plans each turn and writes the replies.

**Check:** **Ticket triage** returns JSON with **order_number 9903**.

---

## Check your work

**Done when:** the FAQ answer cites its source, the price-match question is declined, and Ticket triage returns JSON for order 9903.

- [ ] The FAQ shows **Ready** on the **Knowledge** page.
- [ ] `What items can't be returned?` is answered with a citation to the FAQ.
- [ ] `Do we price-match?` is declined, and the activity map shows no invented answer.
- [ ] **Allow ungrounded responses** and **Use information from the Web** are both **Off**.
- [ ] **Ticket triage** has JSON output with your custom format and a tool description.
- [ ] The activity map shows **Ticket triage** output for order 9903, with **sku** null.

## Stretch (if you finish early)

1. **Turn each switch on and watch.** Change one switch at a time, and turn it back **Off** before the next one:
   - Turn **Allow ungrounded responses** **On**, save and wait about 30 seconds. Start a new test session and ask `Do we price-match?` The agent now gives a confident answer that isn't in the FAQ.
   - Turn it back **Off**. Turn **Use information from the Web** **On**, save and wait about 30 seconds. Start a new test session and ask again. The agent answers with web citations. Open one: it's another company's policy, not Contoso's.
   - Turn it back **Off** and save.

   Off, it says it doesn't know. Ungrounded on, it makes something up. Web on, it quotes someone else's policy.

2. **Show the triage exactly as returned.** Open **Ticket triage** from **Tools**. Under **Completion**, change **After running** from **Don't respond** to **Send specific response**. Insert the output fields into the message, for example `Category: {category}, urgency: {urgency}`. Save, start a new test session and triage the 9903 message again. The chat now shows your fields, not the agent's own wording.

3. **Find the prompt in your solution.** In **Solutions** > **Customer Support Rep Assistant** > **Objects**, find **Ticket triage**. A prompt is its own solution component, stored in Dataverse, so it moves to Test with the agent on Friday.

4. **Look at the agent's model.** On the agent's **Overview** page, open the **Model** list and look at the choices. Don't change it. This model plans every turn and writes the replies. Your own models plug in as tools and agents later in the week.

## If something goes wrong

| Problem | Fix |
|---|---|
| The FAQ stays **In progress** for more than 10 minutes | Refresh the **Knowledge** page. If it shows an error, delete the source and upload the file again |
| The upload is refused | Check you downloaded the `.txt` file itself, not a web page saved as HTML. Open it in Notepad: it starts with `CONTOSO CUSTOMER SUPPORT FAQ` |
| The returns answer has no citation | Check the FAQ is **Ready**, then start a new test session |
| `Do we price-match?` gets an answer | Check both switches are **Off** in **Settings** > **Generative AI** > **Knowledge**, save, wait 30 seconds and start a new test session. In the activity map, check no tool ran: a tool call lets an answer through |
| "A JSON couldn't be generated" | Check the line `Don't include JSON markdown in your answer.` is in the instructions, then test again |
| **Ticket triage** doesn't run | Start the message with `Triage this message:`. Check the tool description is saved |
| **Troubleshoot product** runs as well and asks "Did those checks solve it?" | The orchestrator planned two steps, because the message describes a product problem. Answer the question, then check **Ticket triage** in the activity map |
| **Output: JSON** settings has no **Custom** option | Select **Test** once first, then open the settings again |

## Before you leave

Leave the FAQ, both switches **Off** and **Ticket triage** in place. Lab 4 builds on this agent.

At the end of the day, leave with **Save progress and exit**. Never select **End lab**: it deletes everything you built.

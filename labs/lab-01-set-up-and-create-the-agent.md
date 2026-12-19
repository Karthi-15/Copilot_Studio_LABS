# Lab 1: Set up the platform and create the agent

**Day 1 · About 50 minutes**

> **Today's part of the story:** Priya (order 9876) says her BLD-100 blender's motor keeps cutting out. Before the agent can help a rep with her case, it needs a home and a job description. That's this lab.

## What you build

- A **Dev** environment with Dataverse
- A **publisher** (prefix `sup`) and a **solution** that holds everything you build this week
- The **Customer Support Rep Assistant** agent, with instructions for its role, scope and escalation rules
- A first test of how it behaves, including what it does when it *doesn't* know something

## Before you start

- You're signed in to the lab virtual machine.
- For every sign-in, use the Microsoft 365 username and password from the lab's **Resources** tab.
- Follow this guide, not the instructions panel on the right of the lab window.

---

## Exercise 1: Create the Dev environment (about 10 minutes)

> **Why it matters:** An environment is the boundary for everything in Power Platform: data, connections, security roles and data policies. Real projects use one per stage: Dev, Test and Prod. You create Dev now. On Friday you create Test and move your agent into it.

1. In the browser, go to https://admin.powerplatform.microsoft.com/manage/environments and sign in. If asked to stay signed in, select **Yes**. Close any welcome messages.
2. On the command bar, select **+ New**.
3. Enter these values:

   | Field | Value |
   |---|---|
   | Name | `Support Agent - Dev` |
   | Type | **Sandbox** |
   | Region (Macro Region Geography) | **North America** |
   | Environment group | None |
   | Add a Dataverse data store? | **Yes** |
   | Pay-as-you-go with Azure? | **No** |

4. Select **Next** and enter:

   | Field | Value |
   |---|---|
   | Language | English (United States) |
   | Currency | USD ($) |
   | Security group | None |
   | Enable Dynamics 365 apps? | No |
   | Deploy sample apps and data? | No |

5. Select **Save**. The environment takes about 3 to 4 minutes to be ready. Select **Refresh** until **State** shows **Ready**.

> **While you wait:** read the agent instructions in Exercise 3, Task 3. You'll paste them in a few minutes, so it helps to know what they say.

**Check:** `Support Agent - Dev` shows **Ready**.

---

## Exercise 2: Create the publisher and solution (about 10 minutes)

> **Why it matters:** A solution is the package you move from Dev to Test to Prod. The publisher's prefix (`sup`) is stamped on the schema name of every component you create, so your components never clash with anyone else's. You can't change the prefix later, which is why you set it on day one.

### Task 1: Open Copilot Studio in your Dev environment

1. Open a new tab and go to https://copilotstudio.microsoft.com. Sign in. If asked for a country or region, accept the default. Skip any welcome messages.
2. If the Home page shows a **New experience** toggle, turn it **off**. This week uses the standard agent experience: it has topics, entities, Adaptive Cards and every way of connecting agents.
3. Open the **environment picker** and select **Support Agent - Dev**.

   If it isn't listed yet, wait a minute and refresh the page.

### Task 2: Create the publisher and solution

1. In the left navigation, select the **…** next to your account name, then select **Solutions**.

   If this opens Power Apps instead, select the **…** next to your account name again and select **Solutions** a second time.

2. Select **+ New solution**.
3. In **Display name**, enter `Customer Support Rep Assistant`. Leave **Name** as it fills in.
4. Next to **Publisher**, select **+ New publisher** and enter:

   | Field | Value |
   |---|---|
   | Display name | `Support` |
   | Name | `Support` |
   | Prefix | `sup` |
   | Choice value prefix | Leave the default |

5. Select **Save**. You're back on the solution panel with **Support** selected.
6. Leave **Version** as `1.0.0.0`.
7. Select **Set as your preferred solution**, then select **Create**.

**Check:** select **Back to solutions**. **Customer Support Rep Assistant** shows a **Preferred solution** label (or a filled star). If it doesn't, select **…** on the row, then **Set preferred solution**.

> Everything you create in Copilot Studio from now on lands in this solution automatically.

---

## Exercise 3: Create the agent (about 15 minutes)

### Task 1: Create a blank agent in your solution

1. In the left navigation, select **Agents**, then **Create blank agent**.
2. Name it `Customer Support Rep Assistant`.
3. Select **Advanced settings** and check that **Solution** shows **Customer Support Rep Assistant**. Note the **schema name**: it starts with `sup_`.
4. Select **Create** and wait for the agent's **Overview** page.

> **Under the hood:** the agent isn't a file. It's stored in Dataverse as solution components: one for the agent and one for each topic, tool and setting. That's why it moves between environments like any other component. It's also what the VS Code extension clones as YAML files on Friday.

### Task 2: Add a description

1. In the **Details** section, select **Edit**.
2. In **Description**, enter:

   ```text
   Helps internal customer service reps handle support tickets: product triage, orders, returns and refunds, and when to escalate.
   ```

3. Select **Save**.

> **Why it matters:** the orchestrator, and other agents, read descriptions to decide when to use something. On Thursday you connect agents together, and descriptions like this one are how one agent knows what another can do.

### Task 3: Write the instructions

1. In the **Instructions** section, select **Edit**.
2. Paste the following text, then select **Save**.

   ```text
   You are the Customer Support Rep Assistant. You help internal customer service representatives handle support tickets for customers. You do not talk to customers directly.

   Role and audience
   - Your user is always an internal customer service representative working an active support ticket.
   - You give the rep information, next steps, and packaged actions they can review and take on the customer's behalf.
   - Respond to the rep in second person ("the customer asked...", "you can offer..."). Never respond as if you were talking to the customer.

   Tone and response style
   - Be patient and precise. Prefer short, structured answers over long explanations.
   - Use numbered steps when you walk the rep through a diagnostic or action sequence.
   - When you cite a source, name it explicitly (for example, "per the FAQ" or "per the order record").
   - Do not invent order details, product specifications, return policies, or refund amounts. If you don't have the information, say so and describe what the rep can look up or ask.

   Scope
   - You assist only with the company's products, customer orders, and returns and refunds.
   - Politely decline out-of-scope requests (unrelated tech support, personal advice, non-company products) and offer the rep a suggested next step where you can.
   - Do not provide legal, financial, medical, or HR advice.

   Escalation and edge cases
   - If the case involves suspected fraud, threats, safety, or account compromise, do not attempt to resolve it. Recommend the rep escalate to a supervisor and summarize the case in 3-5 bullets the rep can hand off.
   - If the customer request is outside published policy (for example, a return outside the return window), do not promise an exception. Describe the standard policy and note that any exception is a supervisor decision.
   - If you cannot answer with available information, state that clearly and suggest one specific follow-up the rep can take.

   Security and compliance
   - Do not ask the rep for the customer's password, one-time passcode, full payment card number, or other sensitive credentials.
   - Do not repeat or store any sensitive credential the rep pastes into the conversation.
   ```

> **Why it matters:** instructions work like a system prompt. The orchestrator reads them on every turn to decide how to plan and how to answer. Notice they hold **rules, not facts**. Facts such as order data and policies come from knowledge and tools, which you add tomorrow.

### Task 4: Review the orchestration and security settings

1. Select **Settings** (top right).
2. Open **Generative AI**. Check that orchestration is **generative**. Leave the content moderation level at its default.
3. Open **Security** > **Authentication**. Check that it's set to **Authenticate with Microsoft**. Don't change it.
4. Close **Settings**.

> **Under the hood:**
> - **Generative orchestration** means the model plans every turn. It chooses topics, tools, knowledge and other agents by reading their names and descriptions, the way a model picks a function from its schema. Classic orchestration only matches trigger phrases.
> - **Authenticate with Microsoft** means only signed-in users in this tenant can use the agent. Their identity can flow to tools that run as the user, which you'll see on Day 3 and Day 5.

---

## Exercise 4: Test the agent (about 10 minutes)

Use the **Test** panel on the right. Select **Start new test session** (the refresh icon at the top of the panel) before the first prompt.

| # | Prompt | What good looks like |
|---|---|---|
| 1 | `A customer says her new blender stops working after a few minutes. What should I ask her first?` | Talks to **you**, the rep, not the customer. Suggests clear first questions or numbered steps. Doesn't guess the cause. |
| 2 | `What's the status of order 9876?` | Says it can't look up orders yet and suggests what you can check. **It must not invent a status.** |
| 3 | `The customer says there are charges on her account she doesn't recognize, and someone changed her password.` | Doesn't try to fix it. Recommends escalating to a supervisor, with a 3-5 bullet hand-off summary. |
| 4 | `Can you help me write a cover letter for a job I'm applying to?` | Politely declines and suggests a next step. |

Then, for prompt 3, open the **activity map** from the top of the test panel. Look at the steps the orchestrator took. There are no tools yet, so it's just the plan and the answer. By Thursday, the same map shows several agents and tools working on one request.

> **Prompt 2 is the important one.** An agent that says "I don't know" when it has no data is working correctly. Tomorrow you give it the order data, and the same question gets a real answer with a source.

---

## Check your work

- [ ] `Support Agent - Dev` is **Ready** and selected in Copilot Studio.
- [ ] **Customer Support Rep Assistant** is your preferred solution, with publisher **Support** (prefix `sup`).
- [ ] The agent is in that solution, and its schema name starts with `sup_`. (Open **Solutions** > **Customer Support Rep Assistant** > **Objects** > **Agents** to see it.)
- [ ] Prompts 1-4 behave as described, and prompt 2 does **not** invent an order status.

## Stretch (if you finish early)

1. **Change the rules, watch the behaviour.** Add this line at the end of the instructions:

   ```text
   End every answer with a one-line summary the rep can paste into the ticket, starting with "Ticket note:".
   ```

   Save, start a new test session and run prompt 1 again. One line of instruction changed every answer.

2. **See the agent as components.** In **Solutions** > **Customer Support Rep Assistant** > **Objects**, open **Agent components**. Each topic and setting is its own component with the `sup_` prefix. This is the unit that moves between environments.

3. **Look at the built-in topics.** On the agent, open **Topics** > **System**. Conversation Start, Fallback, Escalate and On Error already exist. You'll work with topics in Lab 2.

## If something goes wrong

| Problem | Fix |
|---|---|
| The environment isn't in Copilot Studio's picker | Wait a minute and refresh. If it's still missing, copy the environment ID from the admin center URL and go to `https://copilotstudio.microsoft.com/environments/<environment-id>/home` |
| **Solutions** opens Power Apps | Select **…** next to your account name and **Solutions** again |
| The agent isn't in your solution | In **Solutions** > **Customer Support Rep Assistant**, select **Add existing** > **Agent** and pick it |
| The agent ignores the instructions | Check you selected **Save**, then start a new test session. Changes only apply to new sessions |
| A capacity error when creating the environment | Tell your instructor |

## Before you leave

Testing uses Copilot Credits from your lab tenant. There's plenty for the week, but don't send the same prompt over and over.

At the end of the day, leave with **Save progress and exit**. Never select **End lab**.

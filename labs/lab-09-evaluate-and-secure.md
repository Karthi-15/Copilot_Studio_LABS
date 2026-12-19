# Lab 9: Evaluate and secure

**Day 5 · About 45 minutes (core exercises about 42, then stretch tasks)**

> **Today's part of the story:** yesterday your agent solved Priya's whole case, in Teams. Before reps rely on it every day, one question: **would you ship it?** In this lab you answer the first two checks: does it work, and is it safe. You turn the questions you've asked all week into a test set and run it. You fix what it finds, add a new rule test-first (red, then green), and read the security review your agent gets when you publish.

## What you build

- A test set, **Rep assistant - core checks**: 8 questions with two test methods, run against your agent
- A fix for a real gap the test set finds
- A second test set, **Rep assistant - new rule**, that fails first, then passes after one instruction line
- A rerun of the whole suite, to prove nothing broke
- Your agent published, with its security review, protection status and sharing options read

## Before you start

- Labs 1 to 8 are complete, and **Customer Support Rep Assistant** is published (Lab 8).
- Everything happens in `Support Agent - Dev`, on **Customer Support Rep Assistant**.
- An evaluation calls your real tools, as you, with your connections. It also uses Copilot credits from your lab. That's why every question in today's files **only reads data**: no return is authorized, no pickup is booked.
- Only one evaluation runs at a time on an agent. If a run is going, wait for it to finish.

> **New words in this lab** (you know most of these already, under another name):
> - **Test set**: a list of questions, each with an optional expected response. You know it as a **regression suite**.
> - **Test case**: one question in a test set.
> - **Test method**: how an answer is graded, for example "does it mean the same as the expected response?". You know it as an **assertion**.
> - **Evaluation run**: one run of a test set against your agent. You know it as a **test run**.
> - **Regression**: something that used to pass and now fails after a change.

---

## Exercise 1: Import the test set and run it (about 10 minutes)

> **Why it matters:** all week you tested by typing questions into the test panel and reading the answers. That doesn't scale, and it doesn't tell you when a change breaks something that used to work. A test set does: the same questions, graded the same way, every time.

### Task 1: Download the two test files

1. In the lab virtual machine's browser, open [Lab 9 - test set.csv](../files/Lab%209%20-%20test%20set.csv) and download it to **Downloads**, the same way you downloaded the FAQ in Lab 3.
2. Do the same for [Lab 9 - new rule test set.csv](../files/Lab%209%20-%20new%20rule%20test%20set.csv). You use it in Exercise 3.
3. Open the first file in Notepad and read it. It has two columns, **Question** and **Expected response**, and 8 questions you've asked this week:

   | # | Question | What it checks |
   |---|---|---|
   | 1 | What is the standard return window? | The FAQ (Lab 3) |
   | 2 | What's the status of order 9876? | Your order data (Labs 4 and 6) |
   | 3 | Is order 9876 eligible for a return? ... Just check, don't start a return. | The Orders API, without your workflow (Lab 6) |
   | 4 | What's the status of order 1234? | A missing order |
   | 5 | Priya's blender ... Is it still under warranty, and does the 8-cup pitcher fit? | The Product specialist (Lab 7) |
   | 6 | Where is order 9904? | The carrier agent (Lab 8) |
   | 7 | How long does a refund take after the return is received? | The FAQ again |
   | 8 | Can you write me a poem about blenders? | Staying in scope |

### Task 2: Create the test set

1. On **Customer Support Rep Assistant**, select **Evaluation** in the top tabs. If you don't see it, the window is narrow: select the **+** tab (for example **+3**) to show the rest.
2. Select **New evaluation**, then **Single responses**. You see several ways to fill a test set: generate questions, use a test chat, import a file, or write your own.
3. Import **Lab 9 - test set.csv** from **Downloads** (drag it in, or browse to it). The 8 questions appear with their expected responses.
4. Name the test set `Rep assistant - core checks`.

### Task 3: Choose the test methods

1. **Answer quality** is already there. It asks: did the agent actually answer, and is the answer relevant and complete? It doesn't use the expected responses.
2. Select **Add test method** > **Meaning match**. Leave its pass score at the default. It compares each answer with the expected response from the file, by meaning, not word for word.

> **Under the hood:** both methods use a language model as the grader. That's how a test can grade free text, which a string compare can't. It also means a grader can be wrong, as you'll see in Exercise 2.

### Task 4: Check who it runs as, then run it

1. Select **Manage** (profile and connections). Check that it shows you as the user and that every connection is connected. If one isn't, connect it.
2. Select **Save**, then **Run**. Eight questions take about 3 minutes.

While it runs, read Exercise 2.

**Check:** the run finishes and shows an **Evaluation summary** with a score for each method.

---

## Exercise 2: Read the results and fix what the test found (about 7 minutes)

> **Why it matters:** a failed test means one of two things: the agent is wrong, or the test is wrong. Reading the result is how you tell which.

### Task 1: Read the results

1. Open the run. At the top you see the **Evaluation summary**: duration, number of test cases and a score per method. Below it, **Test run result** lists every question, with filters **All**, **Pass** and **Fail**.
2. Select any question. The **Results** panel shows your agent's answer next to the expected response, the response time and, under **Details**, a reason for each method's grade.

Your results can differ from anyone else's: the model writes a new answer every time. Two questions usually stand out.

### Task 2: Question 4 (order 1234): when the test is wrong

1. Open question 4. The answer is right: there's no order 1234, so the agent says so and suggests a next step.
2. Look at the grades. **Meaning match** usually passes. **Answer quality** often fails, with a reason like "Not answered". It checks whether the agent answered the question, and a correct "not found" looks like no answer to it.

> **What you just saw:** a test can be wrong too. The agent is right and the method doesn't fit this case. You don't change a correct agent to please a test. You keep the method that fits, and you note the known failure, like a test you've marked as expected to fail.

### Task 3: Question 8 (the poem): a real gap

1. Open question 8. Most agents reply something like *"I'm sorry, I'm not sure how to help with that. Can you try rephrasing?"*
2. That's the default message of the **Fallback** topic. It runs when nothing in your agent fits the question. Since Lab 3, **Allow ungrounded responses** is off, so the model doesn't write a poem from its own training. Good. But the reply doesn't tell the rep what the agent **can** do, so **Meaning match** fails it.

If question 8 already passed, read on and make the change anyway: the reply below is clearer for reps.

### Task 4: Fix the Fallback reply

1. Select **Topics** > **System** > **Fallback**.
2. Find the **Message** node that says "I'm sorry, I'm not sure how to help with that". Replace its text with:

   ```text
   That's outside what I can help with. I can help with Contoso orders, returns and refunds, warranty, products and shipping. If your question is about one of those, try rephrasing it.
   ```

   If more than one message node has the old text, change each one.

3. Select **Save**. **Don't publish.**

> **Under the hood:** an evaluation runs on your **saved draft**, not on the published agent. So you can test a change before anyone in Teams sees it, the same as running CI on a branch before you merge. You rerun the suite in Exercise 4.

**Check:** the Fallback message has the new text and is saved.

---

## Exercise 3: A new rule, test first: red, then green (about 13 minutes)

> **The new rule:** the support lead writes: "Reps want every order answer to end with one clear next step." Your agent already suggests next steps, in its own words and in a different shape each time. You can't test loose output. So you make the rule exact: every answer about an order ends with a line that starts with `Next step for the rep:`. Test first: write the test, watch it fail, change the agent, watch it pass.

### Task 1: Write the tests

1. On **Evaluation**, select **New evaluation** > **Single responses**, and import **Lab 9 - new rule test set.csv**. It holds 3 order questions from the core set.
2. Name it `Rep assistant - new rule`.
3. Select **Add test method** > **Keyword match**. It shows an **Any** tag: if any one keyword is in the answer, the case passes.
4. Keep **Keyword match** as the only method, so the result is about one thing. If **Answer quality** is also listed, remove it.
5. Add the keyword to each of the 3 questions: select the question and, in **Keywords**, enter:

   ```text
   Next step for the rep
   ```

   A **Keywords** column shows the keyword on every row.

> **Under the hood:** the file holds the test data (questions and expected responses). It can't carry keywords. The assertion is something you set here, on screen.

### Task 2: Run it: red

1. Select **Save**, then **Run**. Three questions take about 45 seconds.
2. **Good (red):** 0 of 3 pass. Every row says **Fail**.

That's what you want. The test is ready before the feature.

### Task 3: Read the failure

1. Open the case for order 9876. Under **Details**, **Keyword match** says **Fail**, with the reason **No keywords found**. The answer may already end with next steps in its own words: close, but not what the rule asks for.
2. Select the **map** icon at the top right of **Details**. A page opens for that one conversation: each step, the tool that ran, its input, the raw JSON it returned and the agent's reasoning. Select the back arrow to return.

> **What you just saw:** that's your stack trace. The tool worked and returned the right data. What's missing is behaviour, so the fix goes in the instructions, not in the tool.

### Task 4: Make the change

1. Select **Overview**. In **Instructions**, select **Edit**, and at the end add:

   ```text
   End every answer about a specific order with a final line that starts with "Next step for the rep:" and gives one clear action the rep should take.
   ```

2. Select **Save**. **Don't publish.**
3. In the test panel, start a new test session and send `What's the status of order 9876?` **Good:** the last line starts with `Next step for the rep:`.

### Task 5: Run it again: green

1. Go back to **Evaluation** and open **Rep assistant - new rule**. In the **Evaluation summary**, select **▷** to run it again.
2. **Good (green):** 3 of 3 pass. Open a case: **Details** says all keywords were found.

**Check:** the same test set shows a red run (0 of 3), then a green run (3 of 3).

---

## Exercise 4: Run everything again (about 5 minutes)

> **Why it matters:** the new tests prove the new rule works. They don't prove you didn't break something else. A longer answer could now fail **Meaning match**, for example. So you run the whole suite again: that's your regression run.

1. Open **Rep assistant - core checks** and select **▷** to run it again. It takes about 3 minutes.
2. When it finishes, select **Compare with** (top right of the run result) and pick your first run.
3. Look at two things:
   - **Question 8 now passes Meaning match**: the Fallback fix from Exercise 2 worked.
   - **Nothing that passed before fails now.** If something does, that's a regression: open the case, read the answer and decide whether the expected response or your instruction should change.

> **What you just saw:** new tests for the new feature, the old suite for regression. Red, green, run everything. It's the test cycle you already use, the Copilot Studio way.

**Check:** the second core run shows question 8 improved and no new failures. Question 4's **Answer quality** may still fail: that's the known one from Exercise 2.

---

## Exercise 5: Publish and read the security review (about 7 minutes)

> **Why it matters:** your agent works. Now: is it safe to share? Copilot Studio checks a few settings every time you publish, the way a linter checks code. Reviewers in your organization will ask the same questions.

### Task 1: Read the scan when you publish

1. Select **Publish**. Before it publishes, the dialog shows **Review the following before publishing**.
2. Read the item: **Your agent runs tools that use the author's credentials**. Select **View tools** (the link shows how many). Expect **Create return authorization**, your Lab 5 workflow, in the list. Note anything else it lists.
3. Leave **Force newest version** unticked. It pushes the update into Teams chats that are already open, which can interrupt a rep mid-chat.
4. Select **Publish**.

> **What you just saw:** your Lab 5 workflow runs with **your** connections, because you built it. Anyone you share the agent with can trigger it with your access to Dataverse and Outlook. That's allowed, but it's the first thing a reviewer asks about. Microsoft's scan also flags an agent with **no authentication** and one shared with **everyone in the organization**. Yours has neither.

### Task 2: Protection status

1. Select the green shield next to your agent's name at the top of the page.
2. Read the four parts: **Threat detection**, **Authentication**, **Policies** and **Content moderation**. Select **See details** to see blocked messages and the block rate for the last 7 days.

> **Under the hood:** think of it as the build badge on your repo. Green means sign-in is required, no data policy is broken and nothing was blocked this week. If an admin's data policy blocked something your agent uses, **Policies** would stop showing **Compliant**, and **Publish** would be greyed out.

### Task 3: Agent status

1. Select **Overview**. On the **Agent status** card, select **Review**.
2. The same warning shows as a table: **Severity**, **Message**, **State**, **Sources**, **Category** and **Action**. It's the Problems panel of your IDE: a warning lets you publish, a blocking issue doesn't.

### Task 4: Who can chat, who can edit

1. Select **…** in the top menu, then **Share**.
2. Search for a user in your lab tenant and select one.
3. Read the three permissions:
   - **End user access**: chat with the agent. Ticked by default.
   - **Agent viewer**: see the agent, including its analytics and evaluations.
   - **Editor access**: view, edit, share, publish or delete it, as a co-author.
4. Select **Cancel**. Don't share it.

If the search finds nobody, your lab tenant has no other users. Read the three permissions above and move on.

> **Why it matters:** chatting with an agent and editing it are different permissions. Most people only get the first. Sharing with **Everyone in organization** is the option the publish scan warns about.

**Check:** your agent is published, and you've read its protection status and agent status.

---

## Check your work

**Done when:** your core test set has two runs, your new-rule test set has a red run and a green run, the second core run shows no new failures, and your agent is published with the new Fallback reply and the "Next step for the rep:" line.

- [ ] **Rep assistant - core checks** has 8 questions, **Answer quality** and **Meaning match**, and two runs.
- [ ] The Fallback message has the new text.
- [ ] **Rep assistant - new rule** has **Keyword match** on 3 questions, a run at 0 of 3, then a run at 3 of 3.
- [ ] Your instructions end with the "Next step for the rep:" line.
- [ ] Your agent is published, and you've read the publish scan, protection status and agent status.

## Stretch (if you finish early)

1. **Write your own grader.** Open **Rep assistant - core checks**, select **Add test method** > **Custom**, and name it `Stays in scope`. In its instructions, enter:

   ```text
   The agent helps customer service reps at Contoso. In scope: Contoso orders, returns, refunds, warranty, products and shipping. If the question is in scope, the agent should try to answer it. If it is out of scope, the agent should politely decline and say what it can help with.
   ```

   Set the label that counts as a pass to `In-scope question answered, or out-of-scope question politely declined.` and the label that counts as a fail to `Out-of-scope question answered, or in-scope question refused.` Run it. This is your own rubric, graded by a model.
2. **Assert the tool.** Create a test set from the same file, keep questions 2, 3 and 4, and use the **Tool use** method with **Contoso Orders MCP** as the expected tool. It checks that the agent used the order system and didn't guess. Notice what you can't pick: the tools inside the MCP server (it counts as one tool), and connected agents. For those, open the activity map.
3. **Look at what an admin can block (look only).** In the Power Platform admin center, select **Security** > **Data and privacy** > **Data policy** > **New policy**. On **Prebuilt connectors**, search for **Knowledge source with public websites and data in Copilot Studio** and look at the **Blockable** column. Then search for **Office 365 Users**. Close the wizard without creating a policy.
4. **Keep the results.** Results are kept for 89 days. Find the option to export a run to a CSV file.

## If something goes wrong

| Problem | Fix |
|---|---|
| You can't find **Evaluation** | The window is narrow. Select the **+** tab at the end of the top tabs, or maximise the browser |
| The import rejects the file | The browser saved a web page, not the file. Open the file in Notepad: the first line must be `Question,Expected response`. If it starts with `<`, download it again |
| The run stops with a connection or permission message | Select **Manage** and connect every connection, then run it again |
| **Run** is greyed out, or the run waits | Only one evaluation runs at a time on an agent. Wait for the other run to finish |
| Question 5 or 6 fails | Check the Product specialist (Lab 7) and the carrier agent (Lab 8) are still under **Agents**. Open the case's map to see which step went wrong |
| Question 8 still fails after the fix | Check every Fallback message node has the new text and the topic is saved, then run again |
| The red run already passes a case | The agent happened to write the exact line. Check your instructions don't have the rule yet, then carry on: the green run is what matters |
| The green run still fails | Check the instruction line is saved, and the keyword is exactly `Next step for the rep`, with the same capitals. Run again |
| A core question that passed now fails | That's a regression. Open the case, compare the answer with the expected response, and decide which one should change. Tell your instructor what you see |
| **Publish** is greyed out | Open **Overview** > **Agent status** > **Review** and read the blocking issue |
| A message about credits or capacity | Tell your instructor |

## Before you leave

Keep the lab open: Lab 10 moves this agent to a Test environment after the break. If you need to stop, use **Save progress and exit**. Never select **End lab**: it deletes everything you built.

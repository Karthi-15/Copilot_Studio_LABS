# Lab 10: Monitor and ship with a pipeline

**Day 5 · About 45 minutes (core exercises about 42, then stretch tasks)**

> **Today's part of the story:** your agent passed its tests and its security review. Two checks are left: **can you see what it's doing**, and **can you move it safely**? First you read your agent's Monitor page, with the Teams chats you had yesterday. Then you ship the agent the way Microsoft recommends for moving solutions inside one tenant: with a **pipeline** from Dev to Test. No downloads, no uploads: the pipeline checks the package against Test, asks for the connections, deploys a managed copy and keeps a backup of every version. By the end you know exactly what travels with an agent, and what you set up again in every environment.

## What you build

- A second environment, `Support Agent - Test`, turned into a **Managed Environment**
- A look at your agent's real sessions on the **Monitor** page
- A pipeline, **Support Dev to Test**, from your Dev environment to Test
- Your solution deployed to Test through the pipeline, as a managed solution
- Your agent answering in Test, with its own connections and its own data
- A list of what moved with the solution and what didn't

## Before you start

- Lab 9 is complete, and your agent is published.
- You chatted with your agent in **Teams** in Lab 8. The Monitor page only counts real chats, not the test panel.
- You need the **learner API key** again (Labs 6 and 8). If it's not in Notepad any more, ask your instructor.
- `products.csv` is still in `F:\AB620\Allfiles\sample-data` (Lab 4).

> **New words in this lab** (you know most of these already, under another name):
> - **Session**: one conversation with a real user, from the first message until 30 minutes of silence.
> - **Monitor page**: your agent's analytics. You know it as **product analytics**.
> - **Pipeline**: Power Platform's built-in way to ship a solution from one environment to the next. You know it as a **release pipeline**.
> - **Stage**: one step of a pipeline, such as "deploy to Test". Each stage has one target environment.
> - **Managed Environment**: an environment with extra admin controls switched on. A pipeline can only deploy to a Managed Environment.
> - **Managed solution**: a locked package for Test and Prod. You can't edit it there: you fix in Dev and ship again. You know it as a **release build**.
> - **Connection reference**: a named slot in the solution that says "this tool needs a connection to this connector". Each environment fills the slot with its own connection, like a **config value per environment**.

---

## Exercise 1: Start the Test environment (about 4 minutes)

> **Why it matters:** Dev is where you experiment. Test is where you prove the build works outside Dev, before real users see it. You created Dev on Monday. Test is made the same way, and it takes a few minutes, so you start it now.

1. Go to https://admin.powerplatform.microsoft.com/manage/environments.
2. Select **+ New** and enter the same values as on Monday, with a new name:

   | Field | Value |
   |---|---|
   | Name | `Support Agent - Test` |
   | Type | **Sandbox** |
   | Region | **North America**, the same as Dev |
   | Add a Dataverse data store? | **Yes** |
   | Pay-as-you-go with Azure? | **No** |

3. Select **Next**. Keep English (United States) and USD, no security group, no Dynamics 365 apps, no sample apps. Select **Save**.

Don't wait for it. It takes about 3 to 4 minutes. Go on to Exercise 2.

> **Under the hood:** every environment with Dataverse uses about 1 GB of your tenant's database capacity. Plan Dev, Test and Prod the way you plan servers. Test must be in the same region as Dev: a pipeline only deploys inside one geography unless an admin allows more.

---

## Exercise 2: Read your Monitor page (about 7 minutes)

> **Why it matters:** tests tell you the agent can work. Monitoring tells you how it works for real people: how many sessions, how they ended, which agents were called. Your test panel chats aren't on this page on purpose. It's about real users only.

1. In Copilot Studio, check the environment picker shows `Support Agent - Dev`, and open **Customer Support Rep Assistant**.
2. Select **Monitor** in the top tabs (under the **+** tab if the window is narrow).
3. Keep the default range, **Last 7 days**. It ends yesterday, so your Lab 8 Teams chats are in it and today's aren't.
4. Read the page from the top:
   - **Overview**: **Conversation sessions** should show 1 or 2, from your Teams chats.
   - **Conversation outcomes**: how each session ended: **Resolved**, **Escalated**, **Abandoned** or **Unengaged**.
   - **Agents**: how often your connected agents were called. Look for **Product specialist** and **Fabrikam Express carrier agent**.
   - Many cards say "Not enough traffic" or "Not enough data". That's expected with one or two sessions.
5. Select **See sessions**. Read the line at the top: session data is refreshed every 15 minutes and kept for 28 days.
6. Find your session from yesterday: the date, how long it lasted, the number of messages, its outcome and the channel **Microsoft Teams**. Select the row to open it, and read the conversation.

> **What you just saw:** **Average DAU** probably shows 0. It's the average number of daily users over the range: one user on one day out of seven rounds down to 0. Active users also only count when the agent requires sign-in, as yours does.

> **Under the hood:** the Monitor page is the built-in view. For your own queries and alerts, Copilot Studio can also send its events to **Application Insights**, where every tool call shows up as a dependency with its duration and result code. You saw that in the demo.

**Check:** you found your Teams session from Lab 8 and opened it.

---

## Exercise 3: Get Test and your solution ready (about 6 minutes)

### Task 1: Turn Test into a Managed Environment

1. Go back to the admin center. Check `Support Agent - Test` shows **Ready**, then select it to open its page.
2. Select **Enable Managed Environments** (in the command bar, or as a link next to **Managed environments: No**).
3. In the panel, keep the defaults. If **Solution checker enforcement** shows **Block**, change it to **Warn**, so the checker reports issues without stopping your deployment.
4. Select **Enable**. The page now shows **Managed environments: Yes**.

> **Why it matters:** a pipeline only deploys to a Managed Environment. It's the environment type that comes with the admin controls a release target needs: sharing limits, solution checker rules, usage insights. Your Dev environment doesn't need it.

### Task 2: Make sure the solution has everything

1. In Copilot Studio, select the **…** next to your account name, then **Solutions**, and open **Customer Support Rep Assistant**. (If this opens Power Apps, that's fine.)
2. Look under **Objects**: your two agents, the **Create return authorization** cloud flow, the **Ticket triage** prompt, your custom connectors, the four tables and the connection references.
3. Open **Agents**. On **Customer Support Rep Assistant**, select **⋮** > **Advanced** > **Add required objects**. Do the same on **Product specialist**.
4. Open **Cloud flows**. On **Create return authorization**, select **⋮** > **Advanced** > **Add required objects**.
5. Select **Publish all customizations**.

> **Why it matters:** **Add required objects** follows what each agent and flow **calls**: tools, connectors, connection references. A pipeline ships the solution exactly as it is, and it doesn't publish your changes for you. So you add what's missing and publish first, the way you commit before you push.

**Check:** `Support Agent - Test` shows **Managed environments: Yes**, and you selected **Publish all customizations**.

---

## Exercise 4: Create the pipeline and deploy (about 12 minutes)

### Task 1: Create the pipeline

1. Go to https://make.powerapps.com and check the environment picker (top right) shows `Support Agent - Dev`.
2. Select **Solutions** and open **Customer Support Rep Assistant**.
3. Select **Pipelines** in the left menu. The first time anyone in your tenant opens this page, it sets up the pipelines service for the whole tenant. Give it a minute.
4. Select **Create pipeline** and enter:

   | Field | Value |
   |---|---|
   | **Pipeline name** | `Support Dev to Test` |
   | **Target environment** | `Support Agent - Test` |

5. Select **Save**. The new pipeline is selected, with one stage that deploys to `Support Agent - Test`.

> **Under the hood:** this is a **personal pipeline**: yours, one Dev and up to two targets. In a real organization, admins usually run a shared pipeline with approvals before Prod. The deployment steps you take next are the same.

### Task 2: Deploy

1. On the stage for `Support Agent - Test`, select **Deploy here**.
2. Choose **Now**, then select **Next**. The pipeline checks your solution against Test before it deploys anything: missing dependencies and other common problems show up here, not halfway through.
3. **Connections:** the pipeline lists the connection references that need a connection in Test. For **Microsoft Dataverse** and **Office 365 Outlook**, select an existing connection or create a new one, signing in with your lab credentials.
4. If **Contoso Orders MCP** or **Fabrikam Express carrier agent** is listed and you can't pick a connection for it, leave it and carry on. Those are your own connectors: they only exist in Test after this deployment, so you connect them in Exercise 5.
5. **Review:** read the summary and the **deployment notes**. Copilot drafts them from what's in your solution. Edit them if you like: they're your release notes.
6. Select **Deploy**.

### Task 3: Watch it run

1. The **Run history** shows your deployment, its version and its status. A deployment usually takes about 5 minutes, sometimes longer.
2. While it runs, read the box below and the table in Exercise 6.
3. Wait until the status shows **Succeeded**. Note the version number it deployed.

> **What the pipeline did for you:** it exported your solution as **managed**, checked it against Test, asked for the connections up front, imported it and kept a copy of every version it deployed. By hand, that's an export, a download, an upload, an import wizard and your own backups. It also deploys the same package to every stage in order, so nothing can skip Test on its way to Prod.

**Check:** the run history shows your deployment as **Succeeded**.

---

## Exercise 5: Make it work in Test (about 10 minutes)

### Task 1: Connect your own connectors

Your connection to a connector, and the key inside it, never travel. You create them again in Test. Skip this task if you already picked connections for both in Exercise 4.

1. In Power Apps, switch the environment picker to `Support Agent - Test`.
2. Select **Connections** in the left menu (under **More** if you don't see it), then **+ New connection**.
3. Search for `Contoso Orders MCP`, select it, paste the **learner API key** and select **Create**.
4. Do the same for `Fabrikam Express carrier agent`.
5. Select **Solutions** > **Default Solution** > **Connection references**. Open each reference whose name starts with `sup_CustomerSupportRepAssistant` and that belongs to one of those two connectors. Select the connection you just made, then **Save**.

> **Under the hood:** a managed solution's connection reference can't be edited from inside that solution. The **Default Solution** holds every component in the environment, so it's the way in.

### Task 2: Load the Products rows

The tables came with the solution. Their rows didn't: a solution carries the shape of your data, not the data.

1. In Power Apps, in `Support Agent - Test`, open **Solutions** > **Customer Support Rep Assistant** > **Objects** > **Tables**, and open **Products**. It's empty.
2. Import `products.csv` from `F:\AB620\Allfiles\sample-data`, the same way as in Lab 4: **Import** > **Import data from Excel** > **Upload** > check the mapping > **Import**.
3. Wait a minute, refresh, and check the table has 6 rows.

### Task 3: Publish, specialist first

1. In Copilot Studio, switch to `Support Agent - Test`. Open **Product specialist** and select **Publish**. Your main agent only uses a connected agent's published version.
2. Open **Customer Support Rep Assistant**. Select **Settings** > **Security** > **Authentication** and check it's **Authenticate with Microsoft**. Close **Settings**.
3. Select **Publish**.

### Task 4: Test it in Test

Start a new test session and send these, one at a time:

| # | Send | What good looks like |
|---|---|---|
| 1 | `What's the status of order 9876?` | Priya's order, through **get_order**. The order data comes from the Orders API, the same in every environment |
| 2 | `Priya's blender from order 9876 keeps cutting out. Is it still under warranty, and does the 8-cup pitcher fit?` | The **Product specialist** answers: 24 months, and the pitcher fits |
| 3 | `Where is order 9904?` | The carrier agent: stopped at the Hartford, CT sort hub |

If the test panel shows **Let's get you connected first** or a **Connect** button, connect, then select **Retry**.

For test 2, open the activity map and select **List rows from selected environment**. Under **Inputs**, **Environment** shows `current`. Thanks to the **(Current)** setting from Lab 7, the Test copy reads Test's own Products table, the rows you just imported, not Dev's.

> **What you just saw:** same agent, same answers, a different environment. The build moved. The environment gave it its own connections and its own data.

**Check:** all three questions answer in `Support Agent - Test`.

---

## Exercise 6: What moved, and what didn't (about 3 minutes)

1. In Test, open **Customer Support Rep Assistant** > **Topics** and try to change any topic. You can't: it's part of a managed solution. Note the message you see. You fix in Dev and ship a new version through the pipeline.
2. Select **Channels**: Teams isn't there. Select **…** > **Share**: nobody but you has access. Close it.
3. Select **Evaluation**: your test sets may not be there. Keep your two CSV files: they're your test suite, and you can import them in any environment.

| Moved with the solution | Set again in each environment |
|---|---|
| Both agents, their instructions, topics and settings | Connections and API keys |
| Tools, connected agents and the Ticket triage prompt | Table rows (data) |
| The Create return authorization flow | Channels, such as Teams |
| Custom connectors and connection references (the slots) | Sharing |
| Table definitions (columns, views, forms) | Monitoring and Application Insights settings |

> **What you just saw:** a solution moves the agent's **build**. Everything about **who**, **where** and **which data** belongs to the environment. That's why releases go Dev to Test to Prod with the same package and a different setup each time.

**Check:** you can name two things that moved and two that didn't.

---

## Check your work

**Done when:** `Support Agent - Test` is a Managed Environment, you've read your Teams session on the Monitor page, your pipeline deployed the solution to Test, and your agent answers all three questions there.

- [ ] `Support Agent - Test` shows **Ready** and **Managed environments: Yes**.
- [ ] You opened your Lab 8 Teams session on the **Monitor** page.
- [ ] The pipeline **Support Dev to Test** exists, and its run history shows a **Succeeded** deployment.
- [ ] In Test, the **Contoso Orders MCP** and carrier connection references have connections.
- [ ] **Products** in Test has 6 rows.
- [ ] Your agent answers questions 1 to 3 in Test, and the Product specialist's tool shows **Environment** `current`.

## Stretch (if you finish early)

1. **Ship version 2.** In `Support Agent - Dev`, open **Topics** > **Conversation Start** and add ` (v2)` at the end of the greeting. Save and publish, then **Publish all customizations** in the solution. On the **Pipelines** page, select **Deploy here** again. When it succeeds, publish the agent in Test, start a new test session and check the greeting ends with (v2). Look at the run history: two runs, two versions.
2. **Roll back.** By default a pipeline only deploys a higher version: rolling back means you undo the change in Dev and ship it again, the way you revert a commit and release again. An admin can also allow redeploying an older version: on **Pipelines**, select **Manage pipelines**, open **Support Dev to Test**, set **Allow redeployments of older versions** to **Enabled** and save. Then in the run history, select **…** on your first run > **Redeploy**. Read the warning before you confirm: it overwrites the newer version and any data that came with it.
3. **Run your tests in Test.** In Test, open **Evaluation**, import `Lab 9 - test set.csv` and run it. Same tests, new environment.
4. **Download your sessions.** On the **Monitor** page, select **See sessions** > **Download sessions**, and open the file in Notepad. This is the raw data behind the page.

## If something goes wrong

| Problem | Fix |
|---|---|
| Creating the environment fails with a capacity message | Try again with **Type** **Developer**. Developer environments don't use the tenant's database capacity. In Exercise 3, Task 1, check whether it already shows **Managed environments: Yes**. If that fails too, tell your instructor and follow Exercises 4 to 6 on the instructor's screen |
| **Enable Managed Environments** fails or isn't offered | Tell your instructor the message you see. A pipeline can't deploy to Test without it |
| The Monitor page shows no sessions | Check the range covers yesterday. Test panel chats never show. If you didn't chat in Teams in Lab 8, read the page anyway and ask your neighbour to show you a session |
| A session row doesn't open | Select **Download sessions** and read the file in Notepad |
| **Add required objects** isn't in the menu | Select **⋮** > **Advanced** on the agent's row in the solution, not on the agent page in Copilot Studio |
| **Pipelines** isn't in the solution's left menu | Open the solution from https://make.powerapps.com, in `Support Agent - Dev`. Pipelines don't show in a managed solution or in the Default Solution |
| The pipelines page keeps loading the first time | It's setting up the pipelines service for your tenant. Wait a minute and refresh |
| `Support Agent - Test` isn't in the **Target environment** list | Check it shows **Ready** and **Managed environments: Yes**, and that it's in the same region as Dev. Then create the pipeline again |
| The checks before deploying report a problem | Read it: it names the missing component. Usually **Add required objects** (Exercise 3, Task 2) fixes it. Then select **Deploy here** again |
| The deployment won't continue without a connection for your own connectors | Tell your instructor |
| The deployment fails | Open the run in **Run history** and read the error. Tell your instructor what it says |
| A change you made in Dev isn't in Test | Pipelines deploy what's published. Publish all customizations in Dev and deploy again |
| Test 1 or 3 shows a 401 or a connection error | The connection reference has no connection, or the key has a space in it. Repeat Exercise 5, Task 1 |
| Test 2 says it can't find the product | Check **Products** has 6 rows in Test, and the Product specialist is published in Test |
| The answer is right, but the activity map shows a Dev address under **Environment** | The tool was set to `Support Agent - Dev`, not **(Current)**. Fix it in Dev (Lab 7, Exercise 2) and ship a new version (Stretch 1) |
| The Test agent gives old answers | Publish it in Test, then start a new test session |

## Before you leave

That's the week: one agent, built, tested, secured and shipped. Your lab stays available for a few days after the course; your instructor gives you the date. To keep it, leave with **Save progress and exit**. Selecting **End lab** deletes everything you built.

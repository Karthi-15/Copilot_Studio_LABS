# Lab 6: Connect a real API

**Day 3 · About 50 minutes (core exercises about 45, then stretch tasks)**

> **Today's part of the story:** Priya's blender is defective. Can she return it, and how much does she get back? Those rules don't live in your tables. They live in Contoso's **Orders API**, a real web API with an OpenAPI file and an API key. In this lab your agent calls that API twice over: first through a **custom connector** you build from the OpenAPI file, then through the same API's **MCP server**. You finish with the full case: check the return, then authorize it with your Lab 5 flow.

## What you build

- A **custom connector**, **Contoso Orders**, imported from the API's OpenAPI file and tested
- Two of its operations as tools on your agent, running on your connection
- The same API added as an **MCP server**, with its six tools
- One request that checks eligibility through the API and then creates the return with your Lab 5 flow

## Before you start

- Lab 5 is complete: **Create return authorization** is published and on your agent.
- Your instructor shares the **learner API key** in the chat. Paste it into Notepad on the lab virtual machine so you can copy it later. Don't post it anywhere else.
- The API's address is:

  ```text
  https://contoso-orders.delightfulhill-999e454e.eastus.azurecontainerapps.io
  ```

  In this guide it's written as `<API address>`.
- Everything happens in `Support Agent - Dev`. After every change to the agent: **Save**, then **Start new test session**.

> **New words in this lab:**
> - **Connector**: a ready-made wrapper around an API. You used two in Lab 5: Dataverse and Outlook.
> - **Custom connector**: a connector you build yourself, for an API that has no ready-made one.
> - **Connection**: your signed-in key to a connector. The connector says what the API can do. The connection says who is calling.
> - **MCP server**: an API that describes its own tools, using the Model Context Protocol. Copilot Studio reads the tool list from the server.

---

## Exercise 1: Look at the API (about 5 minutes)

> **Why it matters:** before you connect anything, look at the contract. An OpenAPI file says where the API lives, how to get in and what it can do. Copilot Studio turns each part of it into part of the connector.

1. In the lab virtual machine's browser, open `<API address>/health`. **Good:** `"status": "ok"`.
2. Open `<API address>/openapi-v2.json`. Find these three parts:

   | In the file | What it says | Becomes, in the connector |
   |---|---|---|
   | `host` | Where the API lives | **General** tab |
   | `securityDefinitions` | How to get in: an API key in the `x-api-key` header | **Security** tab |
   | `paths`, with each `operationId` and `description` | What it can do: six operations, such as **GetOrder** | **Definition** tab, one operation each |

3. Press **Ctrl+S** and save the file as `openapi-v2.json` in **Downloads**. You upload it in the next exercise.

> **Under the hood:** custom connectors use OpenAPI 2.0 (also called Swagger). The `description` on each operation and parameter is what the AI reads later to choose a tool and fill its inputs, so on your own APIs, write descriptions for the AI, not only for developers.

---

## Exercise 2: Build the custom connector (about 15 minutes)

### Task 1: Import the OpenAPI file

1. Go to https://make.powerautomate.com. In the environment picker (top right), select `Support Agent - Dev`.
2. In the left navigation, select **Custom connectors**. If it isn't there, select **More** > **Discover all**, then **Custom connectors**.

   Don't start from your solution's **New** menu: that opens a blank connector where you'd type every operation by hand.

3. Select **+ New custom connector** > **Import an OpenAPI file**.
4. In **Connector name**, enter `Contoso Orders`. Select **Import**, choose `openapi-v2.json` from **Downloads**, then select **Continue**.

**Check:** on the **General** tab, **Host** shows `contoso-orders.delightfulhill-999e454e.eastus.azurecontainerapps.io`. If it's empty, the import didn't read the file: start again from step 3.

### Task 2: Walk the tabs

Each tab answers one question. Look, don't change anything.

1. **General: where does the API live?** **Host** and **Base URL** came from the file. Find the **Connect via on-premises data gateway** checkbox and leave it off. That's how a connector reaches an API inside a company network.
2. Select **Security**. **How do I get in?** Authentication type **API Key**, parameter name `x-api-key`, location **Header**. The connector holds the lock. Each connection holds its own key.
3. Select **Definition**. **What can it do?** Six operations are listed on the left. Select **GetOrder**: read its summary, description and operation ID, then its **Request**, which has the `id` path parameter. These descriptions are what the AI reads.
4. **Code** is optional. You can add C# there to reshape requests and responses. You don't need it today.
5. Select **Create connector** and wait for the message that it was created.

### Task 3: Test it

1. Select the **Test** tab, then **+ New connection**.
2. Paste the learner API key and select **Create connection**.

   If this takes you away from the connector, go back to **Custom connectors**, select the pencil (**Edit**) next to **Contoso Orders**, then the **Test** tab.

3. Under **Operations**, select **GetOrder**. In **id**, enter `9876` and select **Test operation**. **Good:** status **200** and Priya's order in the body.
4. Test **GetOrder** again with `1234`. **Good:** status **404**, "No order with ID 1234".

> **Under the hood:** the connector is the definition, shared by everyone in the environment. The connection is yours: it stores your key, and every call through it runs as you. You'll meet that difference again in Exercise 3.

### Task 4: Check it's in your solution

1. In Copilot Studio, open **Solutions** > **Customer Support Rep Assistant** > **Objects**, and look under **Custom connectors**.
2. If **Contoso Orders** isn't there, select **Add existing** > **Automation** > **Custom connector**, select **Contoso Orders** and select **Add**.

> **Why it matters:** your agent's tools will depend on this connector. On Friday the solution moves to Test, and a connector left outside it would stay behind.

**Check:** the **Test** tab returned 200 for `9876`, and **Contoso Orders** is in your solution.

---

## Exercise 3: Add the connector as tools (about 10 minutes)

### Task 1: Add two operations

1. In Copilot Studio, open your agent, select **Tools** > **+ Add a tool**.
2. Search for `Contoso Orders` (a general word like `contoso` can rank other connectors first). Your connector sits in the same list as the ready-made ones.
3. Select **Get order**. If you're asked for a connection, select the one you made in Exercise 2. Add it to the agent.
4. Repeat for **Check return eligibility**. Each operation is its own tool.

### Task 2: Use your connection for everyone

1. Open **Get order** from **Tools**.
2. Look at **Inputs**: `id` is filled **dynamically** by the AI from the chat. You could set a fixed value instead. Leave it.
3. Find the credentials setting. It's set to **End user credentials**. Change it to **Maker-provided credentials**, then select **Save**.
4. Do the same on **Check return eligibility**.

> **Why it matters:** **End user credentials** is the safe default: each person calls the API with their own connection. Your users don't have an API key, so here the agent uses yours (the maker's). Check this setting in every review: with maker credentials, everyone who chats with the agent calls the API as you. You'll see real end-user sign-in tomorrow.

### Task 3: Add two instruction lines

1. Select **Overview**. In **Instructions**, select **Edit**, and at the end add:

   ```text
   Orders API
   - For a specific order, customer, product or shipment, use the Contoso Orders tools.
   - Before you say whether a return is allowed, check return eligibility with the Contoso Orders tools. Never decide eligibility yourself.
   ```

2. Select **Save**.

### Task 4: Test it

| # | Start a new test session, then send | What good looks like |
|---|---|---|
| 1 | `Can order 9876 be returned? The blender is defective.` | The activity map shows **Get order**, then **Check return eligibility**. The agent turned "defective" into the API's `reason` value by itself. The answer: eligible under warranty, refund **129.99**, and a supervisor must approve it (over 100 USD). |
| 2 | `What's the status of order 1234?` | No friendly answer: an error that mentions **404** and **ConnectorRequestFailure**. That's expected. Read the box below. |

Select each tool step in the activity map to see what the AI sent and what came back.

> **What you just saw in test 2:** a connector tool treats any reply that isn't a success (2xx) as a failed call, so the agent stops and the error topic runs. In the test panel you see the details as the maker. A real user would only see an error code. On your own APIs, return "not found" as data (a 200 with `found: false`), or put the call inside an agent flow that catches the error and replies cleanly.

**Check:** test 1 calls both connector tools and says 129.99 needs a supervisor's approval.

---

## Exercise 4: The same API as an MCP server (about 10 minutes)

> **Why it matters:** the Orders API also runs an MCP server. With MCP, the **server** publishes its tool list and their descriptions, and Copilot Studio reads them. Change the server, and every agent that uses it sees the change. With a custom connector, **you** own the descriptions in the connector.

### Task 1: Add the MCP server

1. On your agent, select **Tools** > **+ Add a tool** > **New tool** > **Model Context Protocol**.
2. Enter:

   | Field | Value |
   |---|---|
   | **Server name** | `Contoso Orders MCP` |
   | **Server description** | `Looks up customer orders, customers, products and shipments, and checks whether an order can be returned under the return and warranty rules. Use for any question about a specific order or customer.` |
   | **Server URL** | `<API address>/mcp` |
   | **Authentication** | **API key**, type **Header**, header name `x-api-key` |

3. Select **Create**. When asked for a connection, create a new one with the learner API key, then add the tool to the agent.

### Task 2: Look at the tools, set the credentials

1. Open **Contoso Orders MCP** from **Tools**. Six tools are listed: `get_order`, `find_orders`, `get_customer`, `get_product`, `get_shipment` and `check_return_eligibility`, each with the description the **server** wrote. You can turn single tools off here, but you can't rewrite their descriptions.
2. Change the credentials to **Maker-provided credentials**, for the same reason as Exercise 3, then select **Save**.

### Task 3: Keep one door

The connector tools and the MCP tools now do the same job. Two tools for one job confuse the orchestrator, so keep one.

1. On **Tools**, remove **Get order** and **Check return eligibility** from the agent: select **…** next to each, then **Delete** (or **Remove**). This removes the tools from your agent. The **Contoso Orders** connector stays, so you can add them back any time.
2. Select **Save** if asked.

### Task 4: Test it

1. Start a new test session and send `Can order 9876 be returned? The blender is defective.`
2. **Good:** the activity map now shows **get_order** and **check_return_eligibility** (the MCP tools), and the answer is the same: eligible, 129.99, supervisor approval needed.

If you see "Let's get you connected first" with **Open connection manager**, the credentials are still **End user credentials**. Connect, select **Retry**, then set **Maker-provided credentials** as in Task 2.

> **Under the hood:** same API, same data, same business rules, two doors. The custom connector is a governed, reusable asset: flows and apps can use it too, and admins control it with data policies. The MCP server keeps the tool list with the team that owns the API. In the demo you also saw a third door, the **REST API** tool, which is still in preview.

**Check:** **Tools** lists **Contoso Orders MCP**, the two connector tools are gone, and test 1 answers 129.99 through **check_return_eligibility**.

---

## Exercise 5: Put it together (about 5 minutes)

Your agent now has the API **and** the Lab 5 flow. One request can use both.

1. Start a new test session and send:

   ```text
   Priya on order 9876 says the blender is defective. Check whether it can be returned and, if it can, authorize the return.
   ```

2. Open the activity map.

**What good looks like:** **get_order** (which returns Priya's email), then **check_return_eligibility**, then **Create return authorization** with `customerEmail` `priya@contoso.com`. The reply says the return is eligible under warranty and gives a new RA- number. A new **Returns** row says **Authorized**.

> **What you just saw:** in Lab 5 the agent may have had to ask for Priya's email. Now it gets the email from the order through the API, then passes it to your flow. The agent planned three steps across two kinds of tool from one sentence. Tomorrow, other agents join the plan.

**Check:** one request ran all three tools, and the reply has an RA- number.

---

## Check your work

**Done when:** your agent answers order 9876 through the connector and then through MCP, says the defective blender is eligible for a 129.99 refund, and the combined request creates a return with an RA- number.

- [ ] The **Contoso Orders** custom connector exists, its **Test** tab returned 200 for `9876`, and it's in your solution.
- [ ] **Contoso Orders MCP** is on your agent with six tools and **Maker-provided credentials**.
- [ ] The two connector tools are removed from the agent, so only one door is left.
- [ ] The **Orders API** instruction lines are saved.
- [ ] Exercise 5 ran **get_order**, **check_return_eligibility** and **Create return authorization** from one request.

## Stretch (if you finish early)

1. **Compare the doors on a missing order.** Start a new test session and ask `What's the status of order 1234?` again, now through MCP. Compare it with Exercise 3, test 2. Does the agent get an error, or a plain "not found" answer? The difference comes from how each door reports the API's 404.
2. **Read the connector as a file.** Open **Custom connectors** > **Contoso Orders** > **Edit** > **Definition**, and turn on **Swagger editor**. This is the OpenAPI definition the connector keeps. Find **EligibilityRequest** and its `reason` field: the `enum` lists the five values the AI must choose from. That list is why "the blender is defective" became `defective`. Close it without saving.

## If something goes wrong

| Problem | Fix |
|---|---|
| `/health` doesn't load or is very slow | Tell your instructor |
| The saved file starts with `<html` instead of `{` | The browser saved a web page. Open `<API address>/openapi-v2.json` again and save it again with **Ctrl+S** |
| **Host** is empty after the import | You started a blank connector. Go back to **Custom connectors** > **+ New custom connector** > **Import an OpenAPI file** |
| **Test operation** returns **401** | The key is wrong or has a space in it. Create a new connection and paste the key again |
| **Contoso Orders** doesn't appear in **+ Add a tool** | Search by the connector or operation name, wait a minute and search again. Check you're in `Support Agent - Dev` |
| The credentials setting isn't where this guide says | Look for **Credentials to use** or **Authentication** in the tool's settings. Tell your instructor the label you see |
| "Let's get you connected first" with **Open connection manager** | The tool is still on **End user credentials**. Connect, select **Retry**, then switch to **Maker-provided credentials** |
| The agent answers order questions from the **Orders and customers** knowledge, not the tools | Check the **Orders API** instruction lines are saved, then start a new test session. A question about returning or shipping needs the API |
| The MCP server shows no tools | Check the URL ends in `/mcp` and the key is sent in the `x-api-key` header |
| Order 1234 shows a 404 error with **ConnectorRequestFailure** | Expected for the connector tool. See the box after Exercise 3 |
| Exercise 5 asks for Priya's email | The agent didn't use **get_order** first. Reply `priya@contoso.com`, then check the **Returns** instruction lines from Lab 5 |

## Before you leave

At the end of the day, leave with **Save progress and exit**. Never select **End lab**: it deletes everything you built, and tomorrow's agents join this one.

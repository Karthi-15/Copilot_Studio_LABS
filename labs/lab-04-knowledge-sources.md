# Lab 4: Knowledge sources

**Day 2 · About 50 minutes (core exercises about 35-40, then stretch tasks)**

> **Today's part of the story:** in Lab 1, the agent rightly said it couldn't look up order 9876. Now it gets the data: Priya's order and her customer record, straight from Dataverse tables. By the end, a rep asks about her order and gets a real status with a source, and the agent knows that "VIP" means a Gold customer.

## What you build

- Four Dataverse tables in your solution: **Returns**, **Orders**, **Customer Records** and **Products**
- Sample rows in **Orders**, **Customer Records** and **Products**, imported from CSV (comma-separated values) files
- **Orders** and **Customer Records** as one Dataverse knowledge source, with a description, synonyms and a glossary term
- A test that answers order and customer questions from the tables, with citations

## Before you start

- Lab 3 is complete. In **Settings** > **Generative AI**, **Allow ungrounded responses** and **Use information from the Web** are both **Off**.
- The files for this lab are already on your lab virtual machine:

  | File | Folder |
  |---|---|
  | `additive-components.zip` | `F:\AB620\Instructions\Labs\environment-setup\starter-solutions` |
  | `orders.csv`, `customer-records.csv`, `products.csv` | `F:\AB620\Allfiles\sample-data` |

- After every change: select **Save**, then **Start new test session** before you test. Changes only apply to new sessions.

---

## Exercise 1: Import the tables (about 10 minutes)

> **Why it matters:** the four tables come in a separate solution, the way a platform team ships shared tables to several app teams. You import it, then add its tables to **your** solution, so they move to Test with your agent on Friday. The solution holds the table definitions only. The rows come from the CSV files in Exercise 2.

### Task 1: Import the table solution

1. In Copilot Studio, select the **…** next to your account name, then select **Solutions**.

   If this opens Power Apps instead, select the **…** next to your account name again and select **Solutions** a second time.

2. On the command bar, select **Import solution**.
3. Select **Browse** and go to `F:\AB620\Instructions\Labs\environment-setup\starter-solutions`.
4. Select `additive-components.zip`, then **Open**. Don't unzip it first.
5. Select **Next**, then **Import**.
6. Wait for the message that the import succeeded. It takes a few minutes.

**Check:** the **Solutions** list shows **AB-620 Additive Components**.

### Task 2: Add the tables to your solution

1. Open **Customer Support Rep Assistant**.
2. Select **Add existing**, then **Table**.
3. Select these four tables: **Returns**, **Orders**, **Customer Records** and **Products**.
4. Select **Next**.
5. For each table, select **Include all objects**.
6. Select **Add**.
7. Go back to the **Solutions** list. Check that **Customer Support Rep Assistant** still shows the **Preferred solution** label. If it doesn't, select **…** on its row, then **Set preferred solution**.

> **Under the hood:** "Include all objects" adds each table's columns, views, forms and relationships to your solution, not just the table. The tables' schema names use the `sup` prefix, the same publisher as your agent. Your solution now references components that another solution also contains. That's normal: a component can belong to many solutions, and Dataverse keeps one copy.

**Check:** in **Customer Support Rep Assistant** > **Objects** > **Tables**, the four tables are listed.

---

## Exercise 2: Import the sample rows (about 10 minutes)

> **Why it matters:** a solution carries the shape of your data, not the data. In a real project, rows come from a migration or an integration. Here you load them from CSV files. **Products** isn't used today: Thursday's Product specialist reads it. **Returns** stays empty: Wednesday's workflow writes the first row.

### Task 1: Import the Orders rows

1. In **Customer Support Rep Assistant** > **Objects** > **Tables**, open **Orders**.
2. On the command bar, select **Import**, then **Import data from Excel**. CSV files work here too.
3. If asked to select a table, select **Orders**, then **Next**.
4. Select **Upload**, go to `F:\AB620\Allfiles\sample-data` and select `orders.csv`.
5. Wait for **Mapping status** to show **Mapping was successful**.
6. Select **Map columns** and check that each CSV column maps to the column with the same name. Look closely at **Order ID**, **Customer email**, **SKU**, **Order date** and **Total**. Select **Save changes** if you corrected anything, or close the panel.
7. Select **Import**.

The import runs in the background. Go on to the next table while it runs.

### Task 2: Import the Customer Records and Products rows

1. Repeat Task 1 for **Customer Records**, with `customer-records.csv`. In the mapping, check **Customer email**, **Preferred channel** and **Loyalty tier**.
2. Repeat Task 1 for **Products**, with `products.csv`. In the mapping, check **SKU**.
3. Don't import anything into **Returns**.

### Task 3: Check the rows

1. Open each table and look at its rows. Refresh the page if a table still looks empty: imports take a minute or two.
2. Check the counts:

   | Table | Rows | Look for |
   |---|---|---|
   | **Orders** | 7 | Order **9876** for `priya@contoso.com` |
   | **Customer Records** | 5 | `priya@contoso.com`, preferred channel **Email**, loyalty tier **Gold** |
   | **Products** | 6 | SKU **BLD-100** |
   | **Returns** | 0 | Nothing yet |

3. Back in the solution, select **Publish all customizations**.

> **Under the hood:** "Loyalty tier" and "Preferred channel" are **choice** columns: the CSV holds the label ("Gold"), and Dataverse stores a number behind it. That's why the mapping step checks them. If a label doesn't match a choice, the row fails to import.

**Check:** Orders has 7 rows, Customer Records 5, Products 6, Returns 0.

---

## Exercise 3: Add the tables as knowledge (about 10 minutes)

> **Why it matters:** Dataverse knowledge doesn't copy your rows into the agent. At question time, the agent searches the live tables through Dataverse search, as the signed-in user. That's why it needs **Authenticate with Microsoft**, which you checked in Lab 1. A rep who can't read a table gets no answers from it. In the demo you saw the other model: Azure SQL knowledge, which answers with the maker's connection.

### Task 1: Hand order questions over from the topic to knowledge

In Lab 2, the **Order status** topic answered "I can't look up order details yet". Its description matches every order-status question, so the orchestrator would keep picking it over your new knowledge source.

1. On the agent, select **Topics**.
2. In the list, turn the toggle for **Order status** **Off**.

> **Why it matters:** when a topic's description matches the request, the orchestrator usually picks the topic, and the topic runs its fixed path. Turning it off leaves order questions to knowledge. In Stretch 3 you bring the topic back, with real data.

### Task 2: Add the Dataverse knowledge source

1. Select **Knowledge**, then **Add knowledge**.
2. Select **Dataverse**.
3. Search for and select **Orders** and **Customer Records**. Don't select **Products** or **Returns**.
4. Select **Next**. You see the name and description of the new source.
5. In **Name**, enter `Orders and customers`.
6. In **Description**, enter:

   ```text
   Contoso order records and customer profiles. Orders: order number, customer email and name, order date, SKU, product name, total, order status and ship-to address. Customer profiles: name, email, preferred contact channel, loyalty tier (Gold, Silver, Bronze) and support notes. Use for questions about a specific order, a customer's tier or how they like to be contacted.
   ```

Don't select **Add to agent** yet.

> **Under the hood:** one Dataverse source can hold up to 15 tables. The orchestrator reads this description to decide whether to search the source at all, so name what's in it and when to use it, as you did for tools and topics.

### Task 3: Add synonyms

1. Next to **Synonyms**, select **Edit**.
2. Select the **Orders** table and add these synonyms:

   | Column | Synonyms |
   |---|---|
   | **Order ID** | `order number, order #` |
   | **Status** | `order status, delivery status` |

3. Select the **Customer Records** table and add:

   | Column | Synonyms |
   |---|---|
   | **Loyalty tier** | `tier, membership level` |
   | **Customer email** | `email, email address` |

4. Select the **Back** button to keep your changes.

> **Under the hood:** synonyms tell the model what a column means in the words reps use. They matter most for columns full of numbers, such as **Order ID**: "9876" alone tells the model nothing.

### Task 4: Add a glossary term

1. Next to **Glossary**, select **Edit**.
2. Add a term:

   | Field | Value |
   |---|---|
   | Term | `VIP` |
   | Description | `A customer whose Loyalty tier is Gold in the Customer Records table.` |

3. Select the **Back** button to keep your changes.
4. Select **Add to agent**.

The source appears on the **Knowledge** page. Wait until it shows **Ready**.

> **Under the hood:** VIP (very important person) appears nowhere in your data. A glossary term maps a business word onto columns and values, the same way you'd document a domain term for a new developer. Glossary changes can take up to 15 minutes to apply, which is why you test it last.

**Check:** **Knowledge** lists the FAQ and **Orders and customers**.

---

## Exercise 4: Test the knowledge (about 7 minutes)

Select **Start new test session** before **each** prompt. The agent rewrites each question using the chat so far, so an old question can narrow a new one. After each prompt, open the **activity map** and look at which source was searched.

| # | Prompt | What good looks like |
|---|---|---|
| 1 | `What's the status of order 9876?` | **Delivered**, for Priya N.'s Countertop Blender (700W), with a citation to the **Orders and customers** source. **Order status** doesn't run. |
| 2 | `What membership level is priya@contoso.com?` | **Gold**. The synonym "membership level" led the search to **Loyalty tier**. |
| 3 | `Who are our VIP customers?` | The customers whose loyalty tier is **Gold** in your **Customer Records** table, including **Priya N.** |

Ask prompt 3 **last**. If the agent says it doesn't know who the VIP customers are, the glossary term isn't live yet. Wait a few minutes, start a new test session and ask again.

> **What you just saw:** in Lab 1, prompt 1 got "I can't look that up". Same agent, same instructions, same question: the only change is a knowledge source. The rules stayed in the instructions, and the facts came from the data.

**Check:** prompt 1 gives a real status with a source, and prompt 3 lists the Gold customers, including Priya N.

---

## Check your work

**Done when:** order 9876 gets a real status with a source, and "Who are our VIP customers?" lists the Gold customers in your table, including Priya N.

- [ ] **Customer Support Rep Assistant** contains the four tables and is still your preferred solution.
- [ ] Orders has 7 rows, Customer Records 5, Products 6, and Returns is empty.
- [ ] The **Orders and customers** source holds **Orders** and **Customer Records**, with a description, synonyms and the **VIP** glossary term.
- [ ] **Order status** is turned off.
- [ ] Prompts 1-3 behave as described.

## Stretch (if you finish early)

1. **A SharePoint site as knowledge.** SharePoint answers with each user's own access. In a new tenant, a new file can take hours to become searchable, so build it today and test it on Wednesday morning.
   1. Go to https://www.microsoft365.com, open the app launcher and select **SharePoint**.
   2. Select **+ Create site**, then **Team site**. Name it `Contoso Support Policies` and finish the wizard. Skip adding members.
   3. On the site, open **Documents**, select **+ New** > **Word document**, and paste:

      ```text
      Contoso Returns Policy (for all support staff)
      - Most items can be returned within 30 days of delivery.
      - Opened electronics: 14 days from delivery.
      - Not returnable: perishables, personalized items, gift cards.
      - Refunds go back to the original payment method within 5-7 business days.
      - Refunds over $100 need a supervisor's approval.
      - Outside the return window, a supervisor decides. Don't promise an exception.
      ```

   4. Rename the document `Returns policy`. Copy the site's address from the browser's address bar, up to and including the site name.
   5. On the agent, select **Knowledge** > **Add knowledge** > **SharePoint**. Paste the site address and select **Add**. In **Description**, enter:

      ```text
      Contoso support policies: returns, refunds and refund approval rules. Use for any policy or approval question.
      ```

   6. Select **Add to agent**.
   7. **On Wednesday morning**, start a new test session and ask `Does a $129.99 refund need approval?` Good: yes, a supervisor's approval, citing **Returns policy**. The FAQ doesn't have the $100 rule, so the citation shows which source answered.

2. **Tune a synonym and compare.** Start a new test session and ask `Where was order 9905 shipped to?` Note the answer and the activity map. Then open **Knowledge** > **Orders and customers**, edit the synonyms, and add `shipping address, delivery address` to the **Ship to** column of **Orders**. Wait a few minutes, start a new test session and ask `What's the delivery address for order 9905?` Compare the two answers and what the activity map shows was searched.

3. **Bring the Order status topic back, with real data.** Open **Order status**. Delete its **Send a message** node. In its place, select **+** > **Advanced** > **Generative answers**. In **Input**, select the formula option and enter:

   ```text
   "What is the status of order " & Global.OrderNumber & "?"
   ```

   Under **Data sources**, select **Edit** and choose only **Orders and customers**. Keep **End all topics** at the bottom. Save, turn the topic back **On**, start a new test session and send `Can you check an order for me?`, then `98A`, then `9876`. The topic still checks the format with your regex entity, and knowledge now gives the real status.

## If something goes wrong

| Problem | Fix |
|---|---|
| **Import solution** fails with a missing-component or prefix error | Check you imported into `Support Agent - Dev`, and that your solution's publisher is **Support** (prefix `sup`). Tell your instructor before you try again |
| The tables already exist before you import | Skip Exercise 1, Task 1. Do Task 2, then check the rows in Exercise 2, Task 3 before you import any CSV |
| **Import data from Excel** isn't on the command bar | In Power Apps, select **Tables** > **Import** > **Import data with Dataflows** > **Text/CSV**, and load the same file into the existing table |
| Mapping shows an error on **Loyalty tier** or **Preferred channel** | Select **Map columns**, map the column to the matching choice column, and select **Save changes** |
| A table has more rows than expected | A CSV was imported twice. Select the duplicate rows and delete them |
| **Dataverse** isn't offered in **Add knowledge**, or the tables can't be selected | Dataverse search is off. In the Power Platform admin center, open `Support Agent - Dev` > **Settings** > **Product** > **Features**, turn **Dataverse search** **On**, save, and try again after a few minutes |
| Prompt 1 runs **Order status** and asks for the number | Turn **Order status** **Off** in **Topics**, then start a new test session |
| Prompt 1 says it can't find order 9876 | Check Orders has its rows and the source shows **Ready**. A new source can take a few minutes to be searchable |
| Prompt 3 says it doesn't know who the VIP customers are | The glossary can take up to 15 minutes to apply. Wait, start a new test session and ask again |
| An answer is about the customer you asked about before | Start a new test session before each question |

## Before you leave

At the end of the day, leave with **Save progress and exit**. Never select **End lab**: it deletes everything you built, and Wednesday's workflow writes to your **Returns** table.

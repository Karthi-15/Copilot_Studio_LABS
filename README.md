# Copilot Studio Developer Labs

Five mornings, ten labs, one agent.

All week you build the **Customer Support Rep Assistant**: an agent that helps a retailer's support reps handle tickets end to end. Every lab adds one layer to the same agent, so by Thursday one request runs across three agents, a workflow and a real API.

> **The case you'll solve:** Priya (order 9876) says her BLD-100 blender's motor keeps cutting out after a few minutes. She wants a replacement.

## How to use these labs

- Open the lab virtual machine, then open this repo in the virtual machine's browser.
- Follow **these guides**, not the instructions panel on the right of the lab window.
- Use the Microsoft 365 credentials from the lab's **Resources** tab for every sign-in.
- After every change to your agent, **start a new test session** before testing again.
- At the end of each day, leave with **Save progress and exit**. Never select **End lab**: it deletes everything you built.

## The labs

| Day | Lab | What you build |
|---|---|---|
| Mon | [Lab 1: Set up the platform and create the agent](labs/lab-01-set-up-and-create-the-agent.md) | Dev environment, solution, the agent and its instructions |
| Mon | [Lab 2: Topics, entities and conversation flow](labs/lab-02-topics-entities-and-flow.md) | Greeting, order-status topic with validation, troubleshoot topic with inputs |
| Tue | [Lab 3: Prompts and grounding](labs/lab-03-prompts-and-grounding.md) | A prompt tool with JSON output, grounding rules |
| Tue | [Lab 4: Knowledge sources](labs/lab-04-knowledge-sources.md) | Order and customer tables as Dataverse knowledge, with synonyms and a glossary |
| Wed | [Lab 5: Workflows as tools](labs/lab-05-workflows-as-tools.md) | A return-authorization workflow your agent calls as a tool |
| Wed | [Lab 6: Connect a real API](labs/lab-06-connect-a-real-api.md) | The Orders API as a custom connector from OpenAPI, then as an MCP server |
| Thu | [Lab 7: Hand off to a specialist](labs/lab-07-hand-off-to-a-specialist.md) | A Product specialist agent that reads the Products table, connected to your agent |
| Thu | [Lab 8: Agent2Agent and Teams](labs/lab-08-agent2agent-and-teams.md) | The Fabrikam Express carrier agent over Agent2Agent, the full Priya case, then your agent in Teams |
| Fri | [Lab 9: Evaluate and secure](labs/lab-09-evaluate-and-secure.md) | A test set and its runs, a new rule built test-first (red, then green), and the security review when you publish |
| Fri | [Lab 10: Monitor and ship with a pipeline](labs/lab-10-monitor-and-ship-with-a-pipeline.md) | Your agent's real sessions on the Monitor page, then a pipeline that deploys your solution to a Test environment, where it works with its own connections and data |

The files you download during the labs are in the [files](files) folder.

## Credits

Parts of these labs, the instructions text and the sample data are adapted from the Microsoft Learning course [AB-620T00 Build integrated AI agents in Copilot Studio](https://github.com/MicrosoftLearning/AB-620T00_build_integrated_ai_agents_in_copilot_studio), used under the MIT License. All names, emails and orders are fictional.

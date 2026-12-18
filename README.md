# Customer Satisfaction Agent

A Microsoft Copilot Studio agent for supporting customer satisfaction survey workflows using SharePoint, Power Automate, and connected knowledge sources.

## Overview

The **Customer Satisfaction Agent** is designed to help review customer satisfaction submissions, answer questions using configured knowledge, and support follow-up workflows. It is part of a Microsoft Power Platform solution for Ognat Software Solutions.

## Technology stack

- **Microsoft Copilot Studio:** Conversational agent and orchestration
- **Microsoft SharePoint:** Customer Satisfaction Survey list and knowledge source
- **Microsoft Power Automate:** Automated processing of newly created survey items
- **Microsoft Dataverse:** Contact and Account knowledge sources
- **Excel:** Customer Satisfaction Department Contacts.xlsx knowledge source

## Configured components

| Component | Configuration | Purpose |
| --- | --- | --- |
| Agent | Customer Satisfaction Agent | Conversational interface and processing |
| SharePoint knowledge | Customer Satisfaction Survey | Survey-related information |
| Excel knowledge | Customer Satisfaction Department Contacts.xlsx | Department contact reference |
| Dataverse knowledge | Contact, Account | Related records |
| Agent tool | Create item (SharePoint connector) | Create a SharePoint item when appropriately invoked |
| Agent event trigger | When an item is created | React to a new SharePoint list item |
| Power Automate flow | When an item is created → Get item → Sends a prompt to the specified copilot for processing | Pass newly created item data to the agent |

## Intended workflow

1. A new response is submitted to the **Customer Satisfaction Survey** SharePoint list.
2. A SharePoint **When an item is created** trigger starts the Power Automate flow.
3. **Get item** retrieves the new item using the trigger's dynamic **ID**.
4. **Sends a prompt to the specified copilot for processing** passes item data and processing instructions to the Customer Satisfaction Agent.
5. The agent can analyze feedback and use its configured knowledge and tools, subject to permissions and instructions.
6. To persist analysis results or send notifications, add and configure explicit downstream actions, such as **Update item** or **Send an email (V2)**.

> **Important:** The agent event trigger and the Power Automate flow are both configured components. Verify whether both are enabled for the same list before deployment to avoid duplicate processing.

## Setup

### Prerequisites

- Access to Microsoft Copilot Studio and a Power Platform environment with appropriate capacity/licensing
- Permissions to the SharePoint site and survey list
- Power Automate access and valid SharePoint/Copilot Studio connections
- Access to the Excel and Dataverse knowledge sources, where applicable

### Configuration

1. Create or import the agent in **Copilot Studio**.
2. Configure the **Customer Satisfaction Survey**, department contacts workbook, and Dataverse knowledge sources.
3. Configure the SharePoint **Create item** tool if the agent needs to create records.
4. Configure the SharePoint event trigger if autonomous processing is required.
5. In **Power Automate**, configure the flow:
   - **When an item is created:** select the correct SharePoint site and list.
   - **Get item:** select the same site/list and set **Id** to **ID** from the trigger.
   - **Sends a prompt to the specified copilot for processing:** select **Customer Satisfaction Agent** and supply a clear prompt plus dynamic content from **Get item**.
6. Save, publish the agent, and test using a newly created survey item.
7. Check flow run history and Copilot Studio **Activity** for execution results.

## Example processing prompt

```text
A new customer satisfaction survey response has been submitted.
Review the SharePoint item data below:
[Insert dynamic Body content from Get item]

Summarize the feedback, identify its sentiment, determine whether follow-up
is needed, and suggest the relevant department when supported by the
configured knowledge. Do not invent missing details.
```

Insert the **Body** value using Power Automate dynamic content rather than typing the placeholder literally.

## Testing and troubleshooting

| Symptom | Check |
| --- | --- |
| Flow does not start | SharePoint trigger site/list, connection, and whether the flow is enabled |
| **Get item** fails with missing `id` | Set **Id** to the trigger's dynamic **ID** value |
| Copilot action is skipped | Inspect earlier failed actions in flow run history |
| Agent requests SharePoint access | Approve the trusted connection with an account that has list access |
| Agent runs but no list field changes | Add and map an explicit **Update item** action |
| Agent invokes **Escalate** unexpectedly | Review agent instructions and escalation topic configuration |
| No output in the chat test pane | Check Power Automate run history and Copilot Studio Activity; background triggers do not necessarily appear in the chat test pane |

### Current validation status

During initial testing, the SharePoint trigger succeeded, but **Get item** failed because its `id` input was empty. A subsequent Copilot Studio chat test requested SharePoint knowledge-access consent. Successful end-to-end execution and automated updates have **not yet been confirmed**.

## Suggested repository structure

```text
customer-satisfaction-agent/
├── README.md
├── screenshots/
│   ├── agent-overview.png
│   ├── power-automate-flow.png
│   └── test-results.png
└── solution/                 # Optional exported Power Platform solution
```

Replace screenshot placeholders with your own files and update links after adding them. Do not commit credentials, connection secrets, personal customer data, or sensitive survey responses.

## Future enhancements

- Write sentiment, follow-up status, assigned department, and AI summary back to SharePoint.
- Send department notifications for negative feedback.
- Add duplicate-processing safeguards and error handling.
- Create a reporting dashboard in Power BI.

## Project status

**In development / testing.** Configured components are documented above; production readiness depends on successful end-to-end testing, permissions, and any required downstream actions.

## Author

**Ognat Software Solutions**

## Disclaimer

This is a project implementation and is not an official Microsoft product. Microsoft Copilot Studio, Power Automate, SharePoint, and Dataverse are Microsoft products.

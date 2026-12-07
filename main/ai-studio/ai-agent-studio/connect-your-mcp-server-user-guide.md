---
description: >-
  For anyone using an agent, no admin rights required. If the connector you want
  isn't listed, ask your Connector Manager (admin) - refer to the Admin guide.
---

# Connect your MCP Server User Guide

## Overview

Agents can use MCP connectors (for example GitHub, Atlassian or Splunk) to work with your real data and tools. This requires two actions, both on your agent's **Agent configuration** page:

* **Auth:** Connect your own account to the connector.
* **Tool validation:** Choose what the agent can do on its own and what needs your approval.

## Connect your account

OAuth connections are established per user: each person connects with their own account.

1. Select your agent from your **APPS** list in Symphony Messaging.
2. On the **Agent Configuration** page, select the **Auth** tab.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (142).png" alt="" width="563"><figcaption></figcaption></figure></div>

3. Under **Personal access**, select **Connect** on the connector and sign in with your account.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (143).png" alt="" width="563"><figcaption></figcaption></figure></div>

4. The connector now shows **Connected**.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (117).png" alt="" width="563"><figcaption></figcaption></figure></div>

5. If the connector ever disconnects, return to this page and select **Connect** again. You can also select **Disconnect** at any time.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (118).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Set tool approvals (tool validation)

Choose what the agent can do on its own. In Agent configuration, open the Tool validation tab, expand a connector to see its tools, and set each tool to one of three policies:

* **Always allow:** the tool runs automatically.
* **Always ask:** the tool needs your approval each time.
* **Block:** the tool never runs.

Use **Group actions** to change every tool in a connector at once. Click **Save configuration** when you are done. Reset to defaults restores the original policies.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/image (144).png" alt=""><figcaption></figcaption></figure></div>

## Approve tools in a chat

Open a chat with your agent and start a conversation. When the agent asks for approval to use a tool, you can click **ACCEPT FOR THIS SESSION** to approve all tools for that session, or approve them one by one.

## Troubleshooting

| Issue                                    | What to do                                                                                                                                           |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| The connector isn't listed.              | A new connector can take up to 5 minutes to appear, and configuration updates up to 10 minutes. If your connector still isn't there, ask your admin. |
| The connector shows _Disconnected_.      | Click **Connect** again and sign in.                                                                                                                 |
| Sign-in fails.                           | Try again, then ask your admin to check the connector setup.                                                                                         |
| The agent has no tools from a connector. | Check the connector shows _Connected_ and that its tools aren't set to _Block_ in **Tool validation**.                                               |

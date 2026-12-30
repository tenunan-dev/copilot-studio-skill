# Copilot Studio Core Concepts

Detail distilled from Microsoft Learn (December 2026). For step-by-step tasks, follow the linked official pages.

## Harnesses (runtimes)

A harness is the runtime between your design and the language model: it decides when to call the model, what components to send, interprets responses, and calls tools. Everything you build runs on one of three harnesses; the choice affects behavior, capabilities, and billing.

| Aspect | Microsoft Copilot harness | Customer Conversation harness | Standard harness |
|---|---|---|---|
| Best for | Complex multi-step business processes | Customer-facing voice/chat, contact center | Rule-based agents, structured conversations |
| How it works | Reasons through a goal step by step | Multi-agent (primary + sub-agents) with escalation paths | Follows topics and rules you define |
| Recovery | Retries and finds alternative paths automatically | Escalates to a human representative | Follows the paths you built |
| Files | Creates/edits/reasons over Word, Excel, PowerPoint, PDF | Not a focus | Not a focus |
| Skills and memory | Yes | Yes | Not a focus |
| Publishing | Internal or external | Website chat or phone number | Internal or external |
| Billing | Copilot Credits (usage-based) | Copilot Credits (usage-based) | Copilot Studio capacity model (per-message packs) |

Example fits: accounts payable (read invoices, match POs, route exceptions) → Microsoft Copilot harness; website chat agent with a phone number and human escalation → Customer Conversation harness; internal help desk answering common questions → standard harness.

The Customer Conversation harness is **generally available** (announced in the November 2026 What's New; previously preview since October 2026). Customer Conversation agents consume Copilot Credits based on conversation complexity and modality (digital, GenAI voice, premium voice). An agent on this harness is called a **Customer Assist Agent**; authoring uses a tab-based surface (Build, Preview, Evaluate, Deploy, Monitor) with a primary agent plus sub-agents (shared configuration/ALM) and connected agents (independent, e.g., Azure AI Foundry hosted). Prebuilt contact-center tools include **Escalate** (to Teams Phone, email, or a live agent) and **Biometric Authentication** (caller authentication); the **Microsoft IQ** section connects the agent to **Foundry IQ** (permission-aware, cited answers from organizational data). End-user sign-in isn't supported in Voice conversations, so knowledge sources requiring end-user credentials work only for Chat. Overview: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/overview-customer-conversation

## Agents

- Created by describing in plain language (natural-language build, preview: describe a business goal and Copilot Studio determines the right combination of agents and workflows, creating multiple assets in one session).
- Instructions + knowledge + tools; reasoning decides the next step.
- Generative orchestration on by default; turn it off for classic topic-only mode (topics can still call tools).
- Agent accounts (preview): Entra ID, mailbox, Teams/directory presence; agent completes business processes end to end, responding to email, Teams messages, Office comments with its own identity.
- Upgrade path: standard → Microsoft Copilot harness (preview) carries instructions, tools, prompts; rebuilds topics as skills or workflows; produces a migration report.
- **Task agents (Nov 2026)**: a Copilot harness agent can delegate focused research, analysis, or review to a task agent without creating a separate connected agent for each assignment.
- **Memory GA (Nov 2026, rolling out)**: carries user preferences, corrections, and context into later conversations; may still be preview in some regions.
- Admin sharing controls (Nov 2026) can warn makers about, or block, unsafe sharing of agents with embedded maker credentials (per environment, not retroactive).

## Workflows and agent flows

- **Workflows**: drag-and-drop designer; each step can reason and act; AI generation and end-to-end validation; built-in testing; human-in-the-loop controls. Nodes include extract (pull named values/tables from documents like invoices, contracts, financial statements), Copilot node (preview: run Copilot Chat or a Cowork task grounded in the connected user's mail/files/calendar/chats; call Researcher, Analyst, or Agent Builder agents), and agent node (call a Copilot Studio agent from an agent flow).
- **Agent flows**: established flow format, Power Automate-like authoring, native to Copilot Studio. Standalone, or attached to an agent as a tool that returns results. Can run prompts, call agents, include human review steps.

## Tools

| Tool type | What it does |
|---|---|
| Prebuilt connector | One of thousands of Power Platform connectors (Outlook, Teams, ServiceNow, Dataverse, weather, etc.) |
| Custom connector | Your own REST API wrapped as a connector |
| Prompt | AI Builder text/generative AI prompts (basic, standard, premium tiers by underlying model; premium charges for advanced reasoning) |
| Agent flow | Automation attached as a tool |
| Workflow (preview) | Multistep automated process as a tool for Copilot-harness agents |
| MCP server (preview) | External service exposed via Model Context Protocol |
| Connected agent | Another Copilot Studio agent, Foundry agent, Microsoft 365 Agents SDK agent, or A2A agent (preview) |
| Skill | Reusable capability package (marketplace sharing in preview, with update notifications) |

Tools in an agent vs Microsoft 365 Copilot plugin: tools belong to one agent and its orchestration decides when they run (maker-managed, Power Platform data policies); a plugin packages skills + tools (MCP servers) + agents for use directly in Copilot experiences (admin-managed in Microsoft 365 admin center).

### Custom REST connectors and MCP servers

Two practical ways to give an agent an external API as a tool:

**Custom connector (OpenAPI 2.0 / Swagger)** — best when the API has a small, well-named set of REST operations.
- Import **OpenAPI 2.0 only**, under 1 MB. `securityDefinitions` with `type: apiKey`, `in: header` and a header name (for example `x-api-key`) pre-fills the Security page, so the connection wizard can use API Key auth instead of OAuth.
- Generative orchestration selects actions from their **summary and description** and fills parameters from their descriptions — write action descriptions that say when to use each action, and give parameters clear `description` / `x-ms-summary` text, enums, and bounds. Copilot then reads action results reliably when responses declare real schemas (including field descriptions) rather than a bare `object`.
- Model list endpoints as arrays of objects and wrap paging (`limit`/`offset`) explicitly; include a "list" action and a "get by id" action where relevant so the agent can go from search hit to full record.
- Re-importing a connector updates the action schema, but existing connections may need to be recreated or re-authenticated to pick up new operations.

**MCP server (MCP wizard)** — best when the API already exposes tools over the Model Context Protocol and the agent should choose among them.
- Tools → Add a tool → New tool → Model Context Protocol. **Streamable HTTP only** (legacy SSE transport is not accepted).
- Auth is OAuth 2.0: **Dynamic discovery** if the server supports DCR, or **Manual** where you supply a client id/secret and register the callback URL Microsoft shows after you click Create. API keys are not the MCP wizard's auth model, even if the same service accepts API keys over REST.
- MCP in Copilot Studio rides on Power Platform connectors, so **DLP policies apply** and can block the server regardless of OAuth.
- Streamable HTTP responses can be `text/event-stream` SSE frames; a Power Platform custom connector expects JSON bodies, so don't wrap an SSE MCP endpoint as a generic JSON-RPC REST action — use the MCP wizard for MCP or expose explicit REST actions for the custom connector.

## Knowledge

Add from the Build tab (agent level) or via generative answers node (topic level, standard harness). Uploaded files: PDF, Word, Excel, PowerPoint. Featured sources: public websites, SharePoint, OneDrive for Business, Salesforce, ServiceNow, Azure SQL. Advanced: Azure DevOps Wiki, Azure DevOps Work Items, Bing Custom Search, Custom Connector, Enterprise websites, Confluence. Also: Dataverse tables (with preview unstructured reasoning over Multiline Text and File columns), Copilot connectors (non-Microsoft data indexed for Copilot), Jira. Attachments in a conversation are end-user files, not knowledge sources (maker-defined grounding). SharePoint tip: document titles are a selection signal, so use clear descriptive titles. Work IQ (GA Oct 2026, on by default for new Copilot-harness agents) grounds responses in real-time org context: files, emails, meetings, chats, Business Applications; write operations enabled by default subject to org policy. Fabric IQ (preview) grounds in Microsoft Fabric semantic models.

## Publishing and channels

Publish overview: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels

- Microsoft: Microsoft Copilot app (agent list), Microsoft Teams, SharePoint (standard harness only).
- Web/app: demo website (prebuilt test/demO site), custom web app (iframe embed), native app via Direct Line.
- Preview: MCP client (agent as remote MCP server), A2A client (agent callable by other agents over Agent2Agent protocol), both authenticated with Microsoft Entra ID, early release cycle environments.
- Real-time voice: same agent across voice and digital messaging channels (digital messaging preview); GPT-5-Chat (preview) model for voice customization; Application Insights monitoring. Teams Phone Agent (GA Nov 2026): connect Customer Conversation or standard harness voice agents to Teams Phone Agent for specialized call workflows with seamless handoff; Japan supported on the standard harness.
- Contact center: Genesys, LivePerson, Salesforce, ServiceNow, Dynamics 365 Omnichannel. Escalation/handoff triggers a Microsoft 365 Agents SDK skill routed through Azure Bot Service; handoff requires Dynamics 365 Omnichannel or another engagement hub.
- Teams + Microsoft Copilot setup: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams
- WhatsApp (Azure Communication Services-based): no new agent connections from October 23, 2026; existing ones keep working.

## Autonomous triggers (preview)

https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-add-event-trigger

- Triggers: connected-service events (e.g., new SharePoint item), incoming email, scheduled time.
- Share the autonomous agent so others can run it with their own credentials.
- Combine with agent accounts for fully proactive agents.

## Models

- Standard harness default: GPT-5.5 Chat. Also GA: Claude Opus 4.8 (retiring February 15, 2027). Preview: GPT-5.3 Chat.
- Copilot harness: model dropdown with a multi-provider catalog (OpenAI GPT-6 family: GPT-6.3 Astra GA Dec 16 2026, GPT-6.2 Astra/Sol, GPT-6 Astra/Luna/Sol, GPT-6.1 Sol, GPT-6.1 Terra, GPT-5.6 Terra; Anthropic: Claude Fable 5.2/5.1/5, Claude Opus 5.5/5, Claude Sonnet 5.5, Claude Haiku 5.5; SpaceXAI: Grok 4.6; Mistral: Mistral Large 4); experimental models for early evaluation; external models available (may require data processing/storage outside your organization's geographic boundaries). Provider settings: OpenAI and Anthropic are Microsoft subprocessors (on by default, except Anthropic in EU/EFTA/UK); Claude Fable models require the Anthropic data-retention setting (off by default); SpaceXAI and Mistral are independent processors admins must enable and accept terms for, plus allow per environment/environment group. Retirements: Claude Sonnet 4.6 Feb 1, 2027; Claude Opus 4.8, Claude Opus 5, Claude Sonnet 5, GPT-6 Sol Feb 15, 2027; GPT-5 Chat, GPT-5.6 Sol/Luna retired Nov 12, 2026 (replacement GPT-6 Luna); Mistral Medium 3.5 retired Nov 30, 2026 (replacement Mistral Large 4). Current list: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability
- Model retirement: keep your agent on the current model up to 30 days after Copilot Studio upgrades the default.

## Analytics and evaluations

- Analytics: performance monitoring, custom metrics, session outcomes (standard harness).
- Evaluations: test sets, shared grader library, content safety test method (configurable severity thresholds for hateful, sexual, violent, self-harm content).
- Monitor page: per-agent Copilot Credit consumption with activity breakdown.
- Telemetry: environment-level agent telemetry export to Azure Application Insights via Power Platform admin center (preview).

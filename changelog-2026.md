# Snapshot: Notable Changes from Official What's New (2026)

Recorded from https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new and the Power Platform docs as of December 2026. Releases roll out over several days. Always re-check the What's New page and Roadmap for current status.

## Power Platform notes (2026)

- Effective January 2, 2026, the Power Apps per app SKU is no longer available to new customers through some purchasing channels (existing customers/CSP vary).
- Dataverse for Teams environments are deprecated; use standard environments.
- Unmanaged developer environments (incl. classic Power Apps Developer Plan environments) are deprecated; Developer Plan now provisions managed developer environments.
- Managed environments recommended for at-scale governance; environment groups for bulk policy management.
- Power Platform Licensing Guide current edition: November 2026. Copilot Studio Licensing Guide current edition: December 2026 (November 2026 v2 also published). A dedicated **Copilot Credits Guide** (December 2026) covers credit consumption rates across Copilot workloads.

## Developer tooling (2026)

- The **Copilot Studio extension for Visual Studio Code** is generally available: clone agents to local YAML, edit with IntelliSense, sync with preview/get/apply, Git-based team workflows (https://learn.microsoft.com/en-us/microsoft-copilot-studio/visual-studio-code-extension-overview).
- Microsoft publishes **skills-for-copilot-studio** on GitHub: skills for AI coding agents (GitHub Copilot CLI, Claude Code) to build/edit agent YAML with schema validation and templates (https://github.com/microsoft/skills-for-copilot-studio).
- Copilot Studio MCP lets VS Code and GitHub Copilot CLI create, test, deploy, and monitor agents from inside the tool.
- **Dataverse MCP server**: GitHub Copilot in VS Code and Copilot CLI can connect to a Dataverse environment at `{instance URL}/api/mcp` (GA) or `/api/mcp_preview` (preview), enabled per environment by admins.
- **Power Platform Tools** VS Code extension remains the recommended Power Platform CLI (pac) install, with auto-updates and authentication profile management.

## December 2026

**Weekly check (Dec 28, 2026)**:

- **Copilot-harness model catalog is broader than previously recorded** (model availability page, checked Dec 28, 2026): also GA — OpenAI GPT-6.1 Sol (Oct 9, 2026); Anthropic Claude Sonnet 5.5 (Oct 9, 2026), Claude Sonnet 5 (Aug 7, 2026; retiring Feb 15, 2027), Claude Sonnet 4.6 (Aug 7, 2026; retiring **Feb 1, 2027**, replacement Claude Sonnet 5.5), Claude Opus 5 (Aug 7, 2026; retiring Feb 15, 2027). New providers: **SpaceXAI** (Grok 4.6, GA Oct 27, 2026) and **Mistral AI** (Mistral Large 4, GA Dec 7, 2026); Mistral Medium 3.5 retired Nov 30, 2026 (replacement Mistral Large 4). Copilot-harness retirements: GPT-5 Chat, GPT-5.6 Sol, and GPT-5.6 Luna retired Nov 12, 2026 (replacement GPT-6 Luna; FedRAMP environments keep GPT-5 Chat until further notice, and AU/IN/SG/UK environments with cross-region data movement turned off keep it temporarily); GPT-5.5 Chat retired Oct 31, 2026. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability
- **AI provider settings and data-processing framework** (same page): OpenAI and Anthropic operate as Microsoft subprocessors (on by default, except Anthropic in EU/EFTA and UK); Claude Fable models require the separate Anthropic data-retention setting (off by default); SpaceXAI and Mistral AI are independent processors (off by default; an admin must accept their terms). Enabling a provider doesn't guarantee model access: Power Platform admins must also allow the provider's models per environment or environment group ("Allow external language models for generative responses").
- **Dataverse for Teams deprecation timeline** (deprecations page): creation of new Dataverse for Teams environments ended Nov 15, 2026; unupgraded environments are marked suspended Sept 15, 2027 (warning state only); deletion starts Oct 30, 2027, with permanent deletion 28 days later unless a tenant admin recovers the environment. Upgrade to full Dataverse to keep apps, flows, and agents. https://learn.microsoft.com/en-us/power-platform/important-changes-coming
- **Power Apps deprecations** (same page): "Create descriptions using AI" for model-driven and canvas apps ended Nov 30, 2026 (enter descriptions manually); Power Apps Ideas, "Create a formula", and formula generation from code comments ended Dec 11, 2026 ("Explain this formula/selection" still work); "Rename controls with Copilot" ended Dec 11, 2026; copresence in Power Apps plans and record-level copresence in model-driven apps ended Nov 30, 2026; cross-environment comment import/export in component designers ends Jan 11, 2027.
- **What's New page**: no December 2026 section yet; the latest entries (November 2026) are already recorded below. The Copilot Studio weekly release-notes index (https://learn.microsoft.com/en-us/power-platform/released-versions/copilotstudio/) still lists platform versions 2026.6.x (June 2026) as latest.
- **VS Code tooling unchanged**: Copilot Studio extension latest release remains v1.11.12 (Dec 15, 2026); skills-for-copilot-studio last updated Oct 27, 2026.

**Power Platform suite (extended check)**:

- **Power Platform release wave plan pages are archived** (as of October 2026): the per-wave "planned features" pages (e.g., 2026 release wave 1 for Power Automate, Dataverse) are no longer maintained; current roadmap information lives in the unified Microsoft roadmap. Weekly product release notes remain at https://learn.microsoft.com/en-us/power-platform/released-versions/ (Power Apps, Power Automate) and https://learn.microsoft.com/en-us/dynamics365/released-versions/microsoft-dataverse.
- **Dataverse**: from February 6, 2026 the Dataverse release schedule page moves from a geo-based table to a simplified version-cadence format. Notable 2026 platform features: restore deleted records within a specified timeframe (GA Apr 2026), Dataverse SDK for Python for agentic flows (GA Jun 2026), Dataverse agent users with Microsoft Entra agent identity (GA Aug 2026), improved Dataverse MCP server tools (GA Jun 2026), and Work IQ integration to chat/reason over Dataverse business data in Microsoft 365 Copilot (preview Jun 2026).
- **Power Automate** (2026 wave 1, mostly GA by mid-2026): desktop flows version control, compare flow versions, subflow test suite, PGP encrypt/decrypt, admin-level application automation in unattended runs, process intelligence experience and custom KPIs, export of object-centric process mining to Fabric semantic models (GA Aug 2026); previews include scheduling desktop flows directly, flow chart visualization, connecting to local AI models, and current Python versions in desktop flows.

**Copilot Studio**:

- **Model catalog refresh for the Microsoft Copilot harness** (model availability page, updated Dec 22, 2026): GPT-6 family GA — GPT-6.3 Astra (Dec 16, 2026), GPT-6.2 Astra/Sol (Nov 18, 2026), GPT-6 Astra/Luna/Sol (Oct 9, 2026), GPT-6.1 Terra, GPT-5.6 Terra; Anthropic Claude Fable 5.2/5.1/5, Claude Haiku 5.5, Claude Opus 5.5/5. **Claude Opus 4.8 and GPT-6 Sol retire February 15, 2027.** Model release types: Experimental / Preview / GA, with "Retiring soon"/"Retired" lifecycle labels. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability
- **Retirements in Power Platform (deprecations page, Dec 14, 2026)**: Copilot in the designer for cloud flows and agent flows retired Nov 30, 2026; "Describe it to design it" in Power Automate retired Nov 30, 2026 (replacement: Power Automate plugin in approved AI assistants like GitHub Copilot); data export (preview) inventory export ended Dec 1, 2026 — migrate to the Power Platform inventory API. https://learn.microsoft.com/en-us/power-platform/important-changes-coming
- **Customer Conversation harness documentation published** (GA docs, Dec 17, 2026): agents are "Customer Assist Agents"; tab-based authoring (Build/Preview/Evaluate/Deploy/Monitor); prebuilt tools Escalate and Biometric Authentication; Foundry IQ knowledge layer; voice doesn't support end-user sign-in. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/overview-customer-conversation
- **Training resources**: Microsoft Copilot Agents Labs (https://microsoft.github.io/mcs-labs/) — hands-on labs, bootcamps, and Agent Academy workshops for Copilot Studio; **Microsoft Certified: AI Agent Builder Associate** certification (Exam AB-620: Designing and Building Integrated AI Solutions in Copilot Studio; https://learn.microsoft.com/en-us/credentials/certifications/ai-agent-builder-associate/).
- **SharePoint coverage added to the skill** (new support file `sharepoint.md`): SharePoint fundamentals with a focus on SharePoint lists (column types, views, governance via Microsoft Lists controls), developer access via Microsoft Graph / SharePoint REST v2 (list get/create), SharePoint as a Copilot Studio knowledge source (with Purview sensitivity labels and admin knowledge-source restrictions), Copilot in SharePoint and OneDrive (Copilot Credits), and SharePoint learning paths (dev training, "Extend Microsoft SharePoint – Associate").

- **Customer Conversation harness is generally available** (confirmed in the November 2026 What's New entry and the harnesses overview page): customer-facing agents over speech and chat with specialized sub-agents and human escalation paths. Billed in Copilot Credits; consumption varies by conversation complexity and modality (digital, GenAI voice, premium voice).
- **Copilot Credits Guide (December 2026)**: new dedicated Microsoft guide for Copilot Credit consumption across Copilot workloads (Cowork, Code, Autopilot, Chat, Teams Phone Agent, Copilot Studio, Copilot Managed Runtime, Microsoft Contact Center Intelligence, Business Applications) — complements the Copilot Studio Licensing Guide.
- **VS Code extension updates**: v1.10.19 (Nov 16, 2026) — agent and standalone workflow copying with identity remapping, improved environment-variable sync with conflict-aware merging, Sync NuGet package renamed to `Microsoft.Agents.CopilotStudio.Sync`; v1.11.12 (Dec 15, 2026) — deployment-scoped connection management across environments, support for voice-enabled agents, improved knowledge-file sync/conflict handling, blocked cloning of managed agents. Docs now also describe applying the agent definition to create a new agent or update an existing one in a chosen Dataverse environment.

## November 2026

- **Task agents** for Microsoft Copilot harness agents: delegate focused research, analysis, or review without creating a separate connected agent for each assignment.
- **Success criteria for inline agents in workflows (preview)**: check whether an inline agent's work meets your goals, review individual run results, and track pass rates over time.
- **Sharing controls for agents with embedded maker credentials**: admins can warn makers about unsafe credential use or block applicable sharing and publishing paths, per environment (not retroactive).
- **Teams Phone Agent (GA)**: connect voice agents on the Customer Conversation or standard harness to Teams Phone Agent for specialized call workflows with seamless handoff; Japan now supported on the standard harness.
- **Memory for Microsoft Copilot harness agents (GA)**: carries preferences, corrections, and context into later conversations (GA rolling out; may still be preview in some regions).
- **Apps in Copilot Studio (GA)**: create apps by describing business needs in natural language, refine through conversation, then publish and share; apps follow environment data and sharing policies.
- **Licensing**: apps built in Copilot Studio publish to the **Copilot Managed Runtime host** (GA), a Microsoft-managed, Entra-authenticated runtime for deploying, running, monitoring, and managing apps. App authoring is billed in Copilot Credits (by complexity and generation/iteration); hosting/runtime/management billed in Copilot Credits measured via API calls. Running these apps is included for Power Apps Premium users, subject to Premium request limits; usage above limits is billed at 0.1 Copilot Credits per API call (November 2026 Power Platform Licensing Guide). Apps on the Copilot Managed Runtime can use Microsoft Fabric as a data backend (billed in Copilot Credits). Agentic authoring (building/updating Power Apps in Copilot Cowork) is not included in Power Apps licenses and is billed in Copilot Credits.
- **Business Application tools (including MCP) generally available** (November 2026).
- Copilot Studio Licensing Guide editions: November 2026 (v2) and December 2026; Power Platform Licensing Guide: November 2026; Dynamics 365 Licensing Guide: November 2026.

## October 2026

- **Customer Conversation harness (preview)**: customer-facing agents over speech and chat with specialized sub-agents and human escalation; build from Copilot Studio or the Microsoft Contact Center Intelligence portal (portal only connects to a live contact center). Billed in Copilot Credits.
- Admin control over which knowledge sources makers can add (local files, SharePoint/OneDrive, public websites).
- **Work IQ GA**: on by default for every new Microsoft Copilot harness agent; grounds responses in real-time org context (files, emails, meetings, chats); write operations enabled by default subject to org policy.
- Model retirement grace: keep current AI model up to 30 days after a default-model upgrade.
- **Copilot Studio MCP**: VS Code and GitHub Copilot CLI can create, test, deploy, and monitor agents/workflows.
- **Harness upgrade (preview)**: ask Copilot Studio to upgrade standard → Microsoft Copilot harness; migration report included.
- **MCP and A2A channels (preview)**: expose agent as remote MCP server or A2A agent; Entra ID auth.
- OneDrive for Business knowledge source with Purview sensitivity label support; Add knowledge dialog suggestions; SharePoint title matching.
- **Marketplace-shared skills (preview)**: share skills with specific people or whole org; update notifications.
- **Agent accounts (preview)**: agent with own Entra ID, mailbox, Teams presence; responds to email, Teams messages, Office comments.
- **Autonomous triggers (preview)**: run agent on events (SharePoint, email, schedule); shareable to run with others' credentials.
- Connected agents expanded: Foundry agents, Microsoft 365 Agents SDK agents, A2A agents (preview).
- Models: GPT-5.5 Chat default on standard harness; Claude Opus 4.8 GA; GPT-5.3 Chat preview.
- Privacy statement link at conversation start (preview).
- WhatsApp: no new Azure Communication Services-based connections from October 23, 2026.

## September 2026

- Workflow **extract node**: pull named values/tables from documents (invoices, contracts, financial statements).
- Workflow **Copilot node (preview)**: run Copilot Chat or Cowork tasks grounded in the connected user's mail/files/calendar/chats; call Researcher, Analyst, Agent Builder agents.
- Model dropdown for Copilot-harness agents, experimental models.
- Content safety test method for evaluations (hateful/sexual/violent/self-harm severity thresholds).
- **File attachments GA** for conversations (Excel, PowerPoint, Word added).
- **Dataverse tables as knowledge source**, with preview unstructured reasoning over Multiline Text and File columns.

## August 2026

- **Copilot Credits** usage-based billing for Copilot-harness agents, workflows, apps; pay-as-you-go or one-year prepaid in Power Platform admin center.
- **Fabric IQ (preview)**: ground responses in Microsoft Fabric business data/semantic models.
- **Microsoft Agent 365 onboarding** for Copilot Studio agents (Entra identity, Conditional Access, centralized observability).
- Admin control of image rendering and embedded URLs per environment/environment group.
- Azure SQL tables as knowledge source.
- Work IQ (preview at the time) for real-time shared org context.

## July 2026

- **Microsoft Entra Agent ID auto-created for every new agent**; environment-level opt-out removed.
- Workflow or MCP server as a tool for Copilot-harness agents (preview).
- MCP server Microsoft certification submission (preview).
- Real-time voice agents across voice and digital messaging (digital preview); GPT-5-Chat (preview); Application Insights monitoring.
- Environment-level agent telemetry export to Azure Application Insights (preview).
- File attachments preview for Copilot-harness agents (view agent-created files).

## June 2026

- **Microsoft Copilot harness production-ready preview**: enhanced orchestration runtime, new agent-building experience, alongside standard harness.
- Work IQ for org data access (emails, calendar, files) for Copilot-harness agents.

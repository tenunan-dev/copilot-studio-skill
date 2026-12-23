# SharePoint in the Microsoft Agent Ecosystem

Distilled from Microsoft Learn and Microsoft Support (December 2026). Focus: how SharePoint fits with Copilot Studio and Power Platform, plus SharePoint **lists** fundamentals and developer APIs. Docs hub: https://learn.microsoft.com/en-us/sharepoint/ ; admin introduction: https://learn.microsoft.com/en-us/sharepoint/introduction

## What SharePoint is

SharePoint in Microsoft 365 provides sites (team/communication sites), **lists** (structured data), **libraries** (files with metadata), and OneDrive (personal files). It is one of the primary enterprise content and data sources for Microsoft 365 Copilot and Copilot Studio agents.

## SharePoint lists (fundamentals)

- A **list** is a collection of data rows with typed columns: text, choice, number, currency, date/time, lookup (to another list), person/group, managed metadata, yes/no, calculated, attachment, and more. Lists support views (list, calendar, gallery, custom), validation rules, versioning, item-level permissions, and sharing.
- Lists vs libraries: lists store structured data (rows/columns); libraries store files with optional metadata columns. Many list features (views, permissions, versioning) apply to libraries too.
- What is a list in Microsoft 365: https://support.microsoft.com/en-us/sharepoint/lists/data-and-lists/what-is-a-list-in-microsoft-365
- Introduction to lists: https://support.microsoft.com/en-us/sharepoint/lists/get-started-with-sharepoint/introduction-to-lists
- Create a list: https://support.microsoft.com/en-us/sharepoint/lists/data-and-lists/create-a-list
- Control Microsoft Lists (governance, admin): https://learn.microsoft.com/en-us/sharepoint/control-lists
- Set up your SharePoint site with lists and libraries: https://learn.microsoft.com/en-us/sharepoint/dev/business-apps/get-started/set-up-sharepoint-site-lists-libraries

## Developer access to SharePoint lists

- **Microsoft Graph (SharePoint REST v2)** is the modern API for sites, lists, list items, and columns:
  - SharePoint sites and content API overview: https://learn.microsoft.com/en-us/graph/sharepoint-concept-overview
  - Sites/lists resources: https://learn.microsoft.com/en-us/graph/api/resources/sharepoint?view=graph-rest-1.0
  - Get a list: https://learn.microsoft.com/en-us/graph/api/list-get?view=graph-rest-1.0 ; Create a list: https://learn.microsoft.com/en-us/graph/api/list-create?view=graph-rest-1.0
  - SharePoint REST v2 (Graph) endpoints: https://learn.microsoft.com/en-us/sharepoint/dev/apis/sharepoint-rest-graph
- **Power Platform routes**: the SharePoint connector (get/create/update list items and files) works in Power Apps, Power Automate, and as a Copilot Studio agent tool; SharePoint data can also be surfaced in Dataverse via integration and used as a Copilot Studio knowledge source.

## SharePoint with Copilot Studio and Microsoft 365 Copilot

- **SharePoint as a knowledge source**: https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint ; generative answers from SharePoint/OneDrive: https://learn.microsoft.com/en-us/microsoft-copilot-studio/nlu-generative-answers-sharepoint-onedrive . Document titles are a selection signal for retrieval, so use clear, descriptive titles. Microsoft Purview sensitivity labels are respected (label inheritance).
- **Admin control**: Power Platform admins can restrict which knowledge sources makers may add, including SharePoint and OneDrive (GA Oct 2026), per environment.
- **Triggers and tools**: SharePoint events (e.g., new item) are supported autonomous agent triggers (preview); SharePoint connector actions are common agent tools.
- **Copilot in SharePoint and OneDrive** (billed in Copilot Credits per the December 2026 Copilot Credits Guide): get started: https://learn.microsoft.com/en-us/sharepoint/copilot-in-sharepoint-get-started ; agents in SharePoint: https://support.microsoft.com/en-us/sharepoint/copilot-in-sharepoint/get-started-with-agents-in-sharepoint

## Learning and training

- SharePoint development tutorials and training: https://learn.microsoft.com/en-us/sharepoint/dev/training/training
- "Extend Microsoft SharePoint – Associate" learning path: https://learn.microsoft.com/en-us/training/paths/m365-sharepoint-associate/
- Browse all SharePoint training on Microsoft Learn: https://learn.microsoft.com/en-us/training/browse/?products=sharepoint

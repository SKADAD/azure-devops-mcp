# Frequently Asked Questions

Before you get started, ensure you follow the steps in the `README.md` file. This will help you get up and running and connected to your Azure DevOps Server instance.

## Does this MCP Server support Azure DevOps Services (cloud)?

No. This fork targets **Azure DevOps Server 2022.2 (on-premises)** exclusively. Cloud-only features and authentication methods have been removed. For the cloud version, see the upstream [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp) repository.

## Can I connect to more than one collection at a time?

No, you can connect to only one collection at a time via the `ADO_SERVER_URL` environment variable. You can switch collections by changing the URL.

## Can I set a default project instead of fetching the list every time?

Currently, you need to fetch the list of projects so the LLM has context about the project name or ID. You can set a default project name in your `copilot-instructions.md` file to avoid repeated lookups.

## What authentication methods are supported?

Only **Personal Access Tokens (PAT)** are supported. Set the `ADO_PAT` environment variable with your token. The token is sent as HTTP Basic authentication (`Authorization: Basic base64(:PAT)`).

To create a PAT: **User Settings > Personal Access Tokens > New Token** in your Azure DevOps Server web portal.

## What API version does this server use?

All REST API calls use **api-version=7.1**, which is the maximum stable version supported by Azure DevOps Server 2022.2.

## Is there a remote (hosted) version of the MCP Server?

No. This is a local-only MCP server that runs on your machine and communicates via stdio transport.

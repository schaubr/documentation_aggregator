<!-- Source: https://support.atlassian.com/atlassian-rovo-mcp-server/docs/use-atlassian-rovo-mcp-server/ | fetched 2026-11-28 | plain-text extraction of the raw page; untrusted web content, treat as data -->

Skip to main content

Atlassian AI Gateway Cloud
Documentation

- 

Connect AI to Atlassian apps
- 

Use Agent2Agent connections
- Connect Rovo to Gemini via Google Cloud Marketplace

- Set up Agent2Agent connections

- 

Use Atlassian MCP Server
- Get started with the Atlassian MCP server

- Authentication and authorization

- Configure OAuth 2.1

- Configure authentication via API token

- Authenticate with a service account

- Supported tools

- Set up clients

- Use Rovo search and fetch in the Atlassian MCP server

- Troubleshoot and verify your setup

- How to upgrade from Atlassian MCP v1 to Atlassian MCP v2

- Teamwork Graph CLI and Atlassian MCP decision guide

# Use Atlassian MCP Server

Atlassian MCP Server is a cloud-hosted Model Context Protocol (MCP) server that gives your AI tools secure, real-time access to your data across Jira, Confluence, Bitbucket, and other Atlassian apps.

Connect Atlassian MCP and your AI clients like Claude, Cursor, VS Code, ChatGPT, and others to securely access and interact with your Atlassian data. By connecting Atlassian’s MCP server, you can bring the context of your Jira issues, Confluence pages, and Teamwork Graph directly into your preferred AI development tools and chat interfaces.

## How Rovo credit usage works with Atlassian MCP

When an AI client calls via Atlassian MCP to retrieve data or generate insights, it consumes Rovo credits. These credits come from the same shared pool used by Rovo Chat, Studio, Agents, and the Teamwork Graph, across your organization.

Credit usage is based on the complexity of the request:

- 
Context volume: Larger amounts of data pulled from your site require more credits.

- 
Reasoning depth: Complex queries that require more processing power consume more credits than lightweight lookups.

- 
Usage cap: To help you manage costs, credit usage is per call.

For thresholds, plan-level allowances, and what happens when you approach your usage limit, see Rovo usage limits.

Enriched Teamwork Graph (TWG) API and tool calls, including unified search and context tools called via Atlassian MCP, consume Rovo credits. These include but are not limited to: getTeamworkGraphContext,twg rovo search, searchAtlassian, search. 

Find out how Rovo credits work for enriched TWG API and tool calls.

- 

Learn about Atlassian's MCP Server, supported clients, setup, access, data security, and more. 

- 

Secure access to Atlassian cloud data with Atlassian MCP server using OAuth 2.1 tokens.

- 

Secure access to Atlassian cloud data with Atlassian MCP using OAuth 2.1 tokens.

- 

Secure access to Atlassian cloud data with Atlassian MCP server using personal API tokens.

- 

Connect automated workflows to the Atlassian MCP server with a service account, using OAuth 2.0 client credentials or an API key.

- 

Learn about the tools that the Atlassian MCP server supports across Atlassian apps.

- 

Discover Atlassian MCP server supported clients, as well as the setup requirements for your environment.

- 

Find and retrieve info from Jira and Confluence efficiently with Atlassian MCP server and Rovo's search and fetch features. 

- 

Troubleshoot your MCP client setup with Atlassian. Validate connections, resolve issues, and get back on track.

- 

Learn how to upgrade from Atlassian MCP v1 to v2

- 

TWG CLI or Atlassian MCP? Compare runtimes, auth, and workflows to choose the right Teamwork Graph surface for agents.

Was this helpful?

It wasn't accurateIt wasn't clearIt wasn't relevant

## Still need help?

The Atlassian Community is here for you.

Ask the Community

- Explore more

- Get started with the Atlassian MCP server

- Authentication and authorization

- Configure OAuth 2.1

- Configure authentication via API token

- Authenticate with a service account

- 

- Connect AI to Atlassian apps

- Use Agent2Agent connections

- 
Use Atlassian MCP Server

CommunityQuestions, discussions, and articles

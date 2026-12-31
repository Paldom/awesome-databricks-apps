# Awesome Databricks Apps [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Templates, tools, example apps and guides for building, shipping and operating Databricks Apps.

[Databricks Apps](https://www.databricks.com/product/databricks-apps) runs web apps, APIs and agents inside a Databricks workspace, next to the data, with sign-in handled by the platform. Apps are written in Python or Node.js. [Lakebase](https://www.databricks.com/blog/what-is-a-lakebase) is the managed PostgreSQL database that goes with it.

Every entry is about Databricks Apps, or has a part that is. Links and licenses were checked in December 2026. The projects were not deployed or audited for this list, so read the code before you deploy one next to your data.

## Contents

- [Start here](#start-here)
- [SDKs and tools](#sdks-and-tools)
- [Official templates](#official-templates)
- [Guides by topic](#guides-by-topic)
- [Apps you can deploy](#apps-you-can-deploy)
- [Reference apps](#reference-apps)
- [Starters](#starters)
- [Articles and talks](#articles-and-talks)
- [Community](#community)

## Start here

- [Databricks Apps documentation](https://docs.databricks.com/aws/en/dev-tools/databricks-apps) - Official documentation, with a page for every topic.
- [Databricks Developer](https://developers.databricks.com/) - Official developer site with guides and templates for Apps, Lakebase and agents.
- [Best practices](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/best-practices) - Official rules for security, performance and state.
- [Pricing](https://www.databricks.com/product/pricing/databricks-apps) - Price per compute size; a running app is billed even when nobody uses it.

## SDKs and tools

- [AppKit](https://github.com/databricks/appkit) - Official Node.js and React SDK with plugins for SQL, Lakebase, Genie and model serving; not yet at version 1.0.
- [Databricks SDK for Python](https://github.com/databricks/databricks-sdk-py) - Python client for the workspace, also for creating and deploying apps.
- [Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli) - Creates, validates and deploys apps, and shows their logs.
- [Declarative Automation Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles) - Deploys an app together with its jobs, permissions and other resources; formerly Databricks Asset Bundles.
- [Databricks agent skills](https://github.com/databricks/databricks-agent-skills) - Official skills that teach coding agents to build and deploy Apps.

## Official templates

- [App templates](https://github.com/databricks/app-templates) - Complete collection for Streamlit, Dash, Gradio, Shiny for Python, Flask, FastAPI and Node.js.
- [AppKit example](https://github.com/databricks/app-templates/tree/main/appkit-all-in-one) - App that uses several AppKit plugins at once.
- [Agent template](https://github.com/databricks/app-templates/tree/main/agent-langgraph) - LangGraph agent with a chat interface.
- [MCP server template](https://github.com/databricks/app-templates/tree/main/mcp-server-hello-world) - Minimal custom MCP server.
- [Databricks Apps Examples](https://github.com/databricks-solutions/databricks-apps-examples) - Small apps that each show one pattern, such as authentication, Genie or SQL warehouses.
- [Databricks Apps Cookbook](https://github.com/databricks-solutions/databricks-apps-cookbook) - Snippets for Streamlit, Dash, FastAPI and Reflex; "experimental, for demonstration only" in its own words.

## Guides by topic

- [Authorization](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth) - When to use the app's identity and when the user's.
- [Compute size](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/compute-size) - Sizes, prices per hour and when to scale out.
- [CI/CD with GitHub Actions](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/cicd-github-actions) - Deployment without stored secrets.
- [Telemetry](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/observability) - Logs, traces and metrics in Unity Catalog tables.
- [Lakebase](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/lakebase) - Add a PostgreSQL database to an app.
- [Synced tables](https://docs.databricks.com/aws/en/oltp/projects/sync-tables) - Copy Unity Catalog tables to Lakebase, for fast reads in an app.
- [Custom MCP servers](https://docs.databricks.com/aws/en/agents/mcp-tools/custom-mcp) - Host your own or a third-party MCP server as an app.
- [Genie App Builder](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/genie-app-builder) - Beta; apps built with Genie, which scale to zero.

## Apps you can deploy

- [Kasal](https://github.com/databrickslabs/kasal) - Visual builder for workflows of AI agents, from Databricks Labs.
- [OntoBricks](https://github.com/databrickslabs/ontobricks) - Knowledge graphs on Unity Catalog data, from Databricks Labs.
- [Ontos](https://github.com/databrickslabs/ontos) - Business catalog for Unity Catalog, from Databricks Labs.
- [Coding Agents on Databricks Apps](https://github.com/databrickslabs/coding-agents-databricks-apps) - Browser workspace for coding agents, for one user per app, from Databricks Labs.
- [Agent Control Plane](https://github.com/databricks-solutions/agent-control-plane) - Overview of agents, endpoints and gateway use across workspaces.
- [OpenGenie](https://github.com/raphaelmansuy/opengenie) - Coding agent that works with Unity Catalog, warehouses and jobs.
- [WAF Light Tooling](https://github.com/AbhiDatabricks/Databricks-WAF-Light-Tooling) - Assesses a workspace against the Well-Architected Framework.
- [Databricks Apps Monitor](https://github.com/Paldom/databricks-apps-monitor) - Health, cost and telemetry of all apps in a workspace (by the maintainer).

## Reference apps

- [NYC taxi app with Lakebase](https://github.com/databricks-solutions/databricks-dab-examples/tree/main/knowledge-base/app-react-lakebase) - React and FastAPI app that reads synced tables and is deployed with a bundle.
- [Microbricks](https://github.com/databricks-solutions/microbricks) - Microservices across several apps.
- [Realtime Apps demo](https://github.com/databricks-solutions/realtime-apps-feature-demo) - Streaming telemetry with Lakebase.
- [Financial KPI Reporting](https://github.com/databricks-industry-solutions/financial-kpi-reporting) - Governed monthly KPI reporting across business units, with Lakebase.
- [MCP server with user identity](https://github.com/frizzleqq/databricks-mcp-obo-poc) - Proof of concept of a read-only MCP server that acts with the user's own permissions.
- [Agent Monitoring Demo](https://github.com/databricks-solutions/agent-monitoring-demo-app) - FastAPI app that monitors and evaluates an agent with MLflow 3 traces.
- [Exploring Code with Apps](https://github.com/databricks-industry-solutions/exploring-code-with-databricks-apps) - Explores and summarizes a code base.
- [Genesis Workbench](https://github.com/databricks-industry-solutions/genesis-workbench) - Biological models and workflows for life sciences, with an app as the interface.
- [Automotive Geospatial Accelerator](https://github.com/databricks-industry-solutions/automotive-geospatial-accelerator) - Location and route analysis for vehicle data, with an app that embeds the dashboard.
- [AWS DB Agent Workshop](https://github.com/AnanyaDBJ/aws-db-agent-workshop) - Workshop on building a multi-turn agent and serving it as an app.

## Starters

- [FastAPI Starter](https://github.com/Paldom/databricks-apps-fastapi-starter) - FastAPI template wired for Databricks Apps (by the maintainer).
- [Streamlit Starter](https://github.com/Paldom/databricks-apps-streamlit-vibe-coding-starter) - Streamlit template with instructions and MCP tools for coding agents (by the maintainer).
- [Claude Databricks App Template](https://github.com/databricks-solutions/claude-databricks-app-template) - Template for multi-user apps, made for work with a coding agent.
- [Custom MLflow Review App](https://github.com/databricks-solutions/custom-mlflow-review-app) - Template for apps in which experts label MLflow traces.

## Articles and talks

- [Permission-aware Apps](https://www.databricks.com/blog/now-ga-building-permission-aware-databricks-apps-behalf-user-authorization) - Databricks on user authorization, generally available since October 2026.
- [A builder's guide to scaling Databricks Apps](https://www.databricks.com/blog/builders-guide-scaling-databricks-apps) - When to scale up, out or not at all.
- [Production-ready apps with Lakebase](https://www.databricks.com/blog/how-build-production-ready-data-and-ai-apps-databricks-apps-and-lakebase) - Walkthrough with React, FastAPI, synced tables and a bundle.
- [Lakebase as the transactional layer](https://www.databricks.com/blog/how-use-lakebase-transactional-data-layer-databricks-apps) - Step-by-step guide to an app that writes data.
- [Reverse ETL with Lakebase](https://www.databricks.com/blog/reverse-etl-lakebase-activate-your-lakehouse-data-operational-analytics) - Serves lakehouse tables to an app, step by step.
- [Lakebase and transactions](https://www.linkedin.com/pulse/lakebase-databricks-apps-simple-way-add-transactions-your-lakehouse-e6bwc/) - Short tutorial on writing to Lakebase from an app.
- [Databricks Apps Scaling](https://hiflylabs.com/blog/2026/10/30/databricks-apps-scaling) - Measurements by framework and compute size (by the maintainer's company).
- [Building an AI application in 30 days](https://hiflylabs.com/blog/2025/7/10/build-applications-on-databricks-apps) - Case study on architecture, CI/CD and scaling (by the maintainer's company).
- [How Databricks Apps boosted our productivity](https://medium.com/appic-by-hiflylabs/how-databricks-apps-boosted-our-productivity-da5254485e25) - Lessons from building internal AI tools (by the maintainer's company).
- [Creating Apps with Asset Bundles](https://medium.com/@macikgozm/creating-and-deploying-a-databricks-app-with-asset-bundles-d72ecfea36d2) - Series on deployment with bundles and CI/CD.
- [Vibe coding your first Databricks App](https://medium.com/@AI-on-Databricks/vibe-coding-your-first-databricks-app-8d662f41b959) - Hands-on guide with Dash, Agent Bricks and dashboards.
- [Building custom MCP servers](https://medium.com/@AI-on-Databricks/building-custom-mcp-servers-on-databricks-apps-a-practical-guide-48048480ce62) - Practical guide to MCP servers on Databricks Apps.
- [Rapid prototyping with n8n](https://medium.com/@AI-on-Databricks/rapid-prototyping-ai-systems-with-n8n-in-databricks-182ca146a26a) - Runs n8n as an app to connect agents and MCP tools.
- [Multi-agent supervisor application](https://medium.com/@kaustavpaul-007/building-a-multi-agent-supervisor-application-on-databricks-data-intelligence-platform-f696a4586572) - Tutorial on coordinating several agents.
- [PII management app](https://medium.com/towards-data-engineering/databricks-apps-building-a-pii-management-app-on-databricks-d4b2f936af10) - Interface for PII policies on Unity Catalog system tables.
- [Creating annotation apps](https://www.linkedin.com/pulse/how-create-annotation-app-using-databricks-apps-genai-daniel-baraldi-fh8qf/) - App for labeling data for generative AI.
- [Databricks Apps at Scale](https://www.youtube.com/watch?v=CztBlZCceDI) - Talk on horizontal scaling, session affinity and sharding.
- [Databricks Apps Architecture](https://www.youtube.com/watch?v=r8PNfMjZVfI) - Talk on four principles for fast and secure apps.
- [Building a Production Databricks App](https://www.youtube.com/watch?v=p3Ij_7mXIqQ) - Talk on architecture choices and lessons learned.

## Community

- [Databricks Community](https://community.databricks.com/) - Official forum.
- [r/databricks](https://www.reddit.com/r/databricks/) - Databricks on Reddit.

## Contributing

Suggestions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) has the rules and the format.

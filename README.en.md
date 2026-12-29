# BigValue Real Estate (빅밸류 부동산)

[한국어](README.md) | English

https://github.com/user-attachments/assets/658440a8-6439-45de-9b41-37fcb97f6dc2

BigValue Real Estate is an AI agent plugin for working with residential property data from BigValue Data Marketplace. It supports complex discovery, residential data analysis and comparison, and service development for apartments, officetels, and low-rise multifamily housing in Korea.

The plugin includes skills that describe task workflows and an MCP (Model Context Protocol) connection for data access. MCP is a standard protocol for connecting AI tools to external data. Once installation and authentication are complete, you can request tasks in the chat.

## Available skills

| Skill | Main features | Documentation |
| --- | --- | --- |
| API Key Setup | Prepares issuance links and guides allowed origins and key storage for browser or server calls. | [bigvalue-api-key-setup](skills/bigvalue-api-key-setup/SKILL.md) |
| Residential Complex Finder | Finds complexes by criteria such as location, number of households, floor area, and price. Distinguishes verified criteria from items that need further checking. | [residential-complex-finder](skills/residential-complex-finder/SKILL.md) |
| Residential Diagnostic Report | Analyzes transactions, prices, location, and housing composition for a complex or area, highlighting key findings and caveats. | [residential-diagnostic-report](skills/residential-diagnostic-report/SKILL.md) |
| Residential Comparison Report | Compares two or more complexes, areas, or other targets using consistent criteria. Provides rankings or priorities on request. | [residential-comparison-report](skills/residential-comparison-report/SKILL.md) |
| Residential Service Development | Supports data integration and code generation for services with complex search, maps, and complex, building, and unit details. | [data-marketplace-residential-service](skills/data-marketplace-residential-service/SKILL.md) |

The plugin also includes a [setup skill](skills/setup/SKILL.md) for checking the connection after installation.

## Installation and authentication

Choose the installation method for your tool. Do not install both the plugin and individual skills in the same tool.

The plugin and skills are publicly available for installation. To access data, sign up at [BigValue Data Marketplace](https://datamarket.bigvalue.ai/), then sign in with your BigValue account and grant access when connecting MCP.

The MCP connection uses OAuth, so you do not need to enter an API key. Available data and usage limits depend on your account's plan and the service terms.

### Claude Code

In a version of Claude Code that supports plugins, enter the following commands in the chat:

```text
/plugin marketplace add BigValue-Agent/data-marketplace-agent-skills
/plugin install bigvalue-realestate@bigvalue-agent-skills
```

Follow the installation prompts to select the installation scope. If the plugin needs to be reloaded, run:

```text
/reload-plugins
```

The plugin registers its bundled MCP server automatically. In `/mcp`, select `bigvalue-realestate` and complete sign-in in your browser. After signing in, start a new session and check the connection with:

```text
/bigvalue-realestate:setup
```

### Codex CLI

You need a version of Codex CLI that supports `codex plugin`. In a terminal, register the marketplace and install the plugin:

```bash
codex plugin marketplace add BigValue-Agent/data-marketplace-agent-skills
codex plugin add bigvalue-realestate@bigvalue-agent-skills
```

The plugin registers its bundled MCP server automatically. Run the following command yourself and complete sign-in in your browser:

```bash
codex mcp login bigvalue-realestate
```

After installation and authentication, restart Codex and check the registered MCP servers in a terminal:

```bash
codex mcp list --json
```

Then enter one of the usage examples below in a new chat to confirm that data can be retrieved.

### ChatGPT desktop

You can use the plugin in a ChatGPT desktop app that supports local marketplaces. With Codex CLI installed, register this repository from a terminal:

```bash
codex plugin marketplace add BigValue-Agent/data-marketplace-agent-skills
```

Restart the app, then select the registered marketplace in the Plugins Directory in Work mode or Codex. Install `빅밸류 부동산 (BigValue Real Estate)` and complete sign-in in your browser.

Local marketplaces are separate from the public plugin directory. Available menus and administrative policies may vary by environment. See the [OpenAI plugin documentation](https://developers.openai.com/plugins/build/plugins) for details.

### Cursor (Grok Build) local test

1. With local plugin imports enabled, copy the contents of this repository to `~/.cursor/plugins/local/bigvalue-realestate/`. The folder should directly contain `.cursor-plugin/plugin.json`, `.mcp.json` and `skills/`.
2. Restart the editor. Check **Customize** for the skills and the bundled MCP server. Skip manual MCP registration to avoid a duplicate connection.
3. Select the BigValue connection, sign in and grant access in the browser. Try asking “Use `get_product_contract` to list the required inputs for `realdeal_history`. Do not retrieve transaction records.”

[Local plugin testing guide](https://docs.grok.com/build/agents-window/plugins#test-plugins-locally)

### Skills-only installation

For other AI tools that support skill installation, use the following command. Node.js and npm are required.

```bash
npx skills add BigValue-Agent/data-marketplace-agent-skills
```

Follow the prompts to select your tool and the skills to install. This does not configure MCP. To access data, set up the connection separately using the [BigValue AI connection guide](https://datamarket.bigvalue.ai/ai#platforms).

The same guide covers connecting data access alone in tools such as ChatGPT. Connecting MCP alone does not install the skills in this repository.

### Checking the connection

If the connection still fails after authentication, try again in a new session. If you installed the plugin, do not register another MCP server with the same name; follow the [connection check instructions](skills/setup/SKILL.md). For a skills-only installation, review the settings for your tool in the [BigValue AI connection guide](https://datamarket.bigvalue.ai/ai#platforms).

## Usage examples

After installation and authentication, enter a request in the chat, such as one of the examples below.

Discovery, analysis, and comparison results are provided in Markdown by default. You can also request an HTML report. No file upload or map API key is required for these tasks.

### Find complexes by criteria

```text
Find apartment complexes in Mapo-gu where units with 84 m² of exclusive-use floor area
have recently sold for KRW 1.2 billion or less. I'd prefer somewhere near a subway station.
```

Results include information relevant to your criteria, such as transaction prices and distances to stations. Items that could not be verified are marked separately.

This searches for candidate complexes, not currently available listings or asking prices.

### Analyze a residential market

```text
How active is the apartment market in Jamsil-dong these days?
Summarize recent transaction prices and transaction volume.
```

The report summarizes transaction price ranges and volume for the period covered, with caveats for interpreting the data.

### Compare residential properties

```text
I'm considering moving to either Ricenz or Helio City.
Compare prices, transport access, and nearby amenities.
```

Results compare prices, transport access, and nearby amenities by category. If you request a ranking, the evaluation criteria are included.

### Build a residential service

```text
Build a web service where I can find apartment complexes on a map in an area I'm interested in
and click a complex to view its recent transactions.
```

The skill connects the required data and generates service code. The map-service template is reference code for development, not a finished application ready for deployment. Adapt it to your requirements; see the [map-service template guide](skills/data-marketplace-residential-service/assets/map-service/README.md) for its structure and setup instructions.

## Service development setup

API calls from the generated service require an API key separate from MCP sign-in. See the [API Key Setup skill](skills/bigvalue-api-key-setup/SKILL.md) for key issuance and configuration appropriate to where the API calls run.

The default API base URL is `https://datamarket-api.bigvalue.ai`. A map SDK may require a separate provider key and domain configuration.

## Related documentation

- [BigValue AI connection guide](https://datamarket.bigvalue.ai/ai): Data connection and authentication instructions for each tool
- [Terms of Service](https://datamarket.bigvalue.ai/legal/terms): Account, plan, and data usage terms
- [Data product documentation index](https://datamarket.bigvalue.ai/llms.txt): Current product-specific filters, fields, and response documentation
- [Plugin connection check](skills/setup/SKILL.md): Installation and MCP authentication checks
- [Map-service template](skills/data-marketplace-residential-service/assets/map-service/README.md): Service structure and setup instructions

## License

The code, skill documentation, and templates in this repository are licensed under the MIT License. See [LICENSE.md](LICENSE.md) for details.

Data and services provided through BigValue MCP and APIs are subject to the [Terms of Service](https://datamarket.bigvalue.ai/legal/terms) and the applicable data product terms. The repository license does not grant permission to redistribute or resell that data.

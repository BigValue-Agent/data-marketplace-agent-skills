# BigValue Real Estate (빅밸류 부동산)

[한국어](README.md) | English

BigValue Real Estate is a plugin that uses residential real-estate data from the BigValue Data Marketplace. It supports finding complexes by condition, diagnosing and comparing residential data, and building real-estate services for apartments, officetels, and row houses in Korea.

The plugin includes skills that describe task workflows and an MCP connection for data access.

## Available skills

| Skill | Main features | Documentation |
| --- | --- | --- |
| API Key Setup | Prepares issuance links and guides allowed origins and key storage for browser or server calls. | [bigvalue-api-key-setup](skills/bigvalue-api-key-setup/SKILL.md) |
| Residential Complex Finder | Finds complexes by criteria such as location, number of households, floor area, and price. Distinguishes verified criteria from items that need further checking. | [residential-complex-finder](skills/residential-complex-finder/SKILL.md) |
| Residential Diagnostic Report | Analyzes transactions, prices, location, and housing composition for a complex or area, highlighting key findings and caveats. | [residential-diagnostic-report](skills/residential-diagnostic-report/SKILL.md) |
| Residential Comparison Report | Compares two or more complexes, areas, or other targets using consistent criteria. Provides rankings or priorities on request. | [residential-comparison-report](skills/residential-comparison-report/SKILL.md) |
| Residential Service Development | Supports data integration and code generation for services with complex search, maps, and complex, building, and unit details. | [data-marketplace-residential-service](skills/data-marketplace-residential-service/SKILL.md) |

The plugin also includes a [setup skill](skills/setup/SKILL.md) for checking the connection.

## Account and authentication

Data access requires a [BigValue Data Marketplace](https://datamarket.bigvalue.ai/) account. The first time you request data, a browser window opens where you sign in with your BigValue account and approve access. No API key is entered, and available data and usage follow your account's plan.

## Usage examples

After connecting with your BigValue account, enter a request in the chat, such as one of the examples below.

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

The skill connects the required data and generates service code. Review and adapt the generated code to your requirements.

## Service development setup

API calls from a generated service need an API key separate from the MCP sign-in. See the [API key setup skill](skills/bigvalue-api-key-setup/SKILL.md) for issuing keys and where to keep them. Map SDKs may need their own provider keys and domain settings.

## Related documentation

- [BigValue AI connection guide](https://datamarket.bigvalue.ai/ai): Data connection and authentication by tool
- [Terms of service](https://datamarket.bigvalue.ai/legal/terms): Account, plan, and data usage terms
- [Privacy policy](https://bigvalue.ai/policy)

## License

The code, skill documentation, and templates in this repository are licensed under the MIT License. See [LICENSE.md](LICENSE.md) for details.

Data and services provided through BigValue MCP and APIs are subject to the [Terms of Service](https://datamarket.bigvalue.ai/legal/terms) and the applicable data product terms. The repository license does not grant permission to redistribute or resell that data.

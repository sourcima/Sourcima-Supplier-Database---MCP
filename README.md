# Sourcima Supplier Database — MCP Server

![Sourcima manufacturing supplier database showing UK CNC machining suppliers and search filters](sourcima-supplier-database.webp)

Official Model Context Protocol (MCP) server for the [Sourcima manufacturing supplier database](https://sourcima.com/supplier-database), enabling AI-powered supplier discovery, industrial sourcing and procurement. Search for custom manufacturers by country, manufacturing capabilities, production processes, materials and certifications, and retrieve public supplier profiles through compatible AI assistants.

**[Search the public manufacturer directory](https://app.sourcima.com/company) · [Connect your AI assistant](https://app.sourcima.com/company/ai-integrations) · [MCP tool reference](docs/tools.md)**

Sourcima helps engineers, procurement teams and sourcing professionals find manufacturing partners for CNC machining, sheet metal fabrication, injection moulding, additive manufacturing (3D printing), die casting, extrusion and other supported industrial processes.

## About Sourcima

[Sourcima](https://sourcima.com) is a digital manufacturing sourcing and procurement platform that connects buyers directly with custom manufacturers. It combines an openly accessible manufacturing supplier database with a digital request for quotation (RFQ) workflow, giving buyers direct visibility of manufacturers, their capabilities, locations and publicly listed certifications.

### For manufacturers and suppliers

Manufacturers can create a supplier account, build and publish a public company profile, and showcase their manufacturing capabilities, production processes, materials, finishing capabilities, certifications and industries served. Public profiles help manufacturers become discoverable to engineers, procurement teams and potential customers through the [supplier database](https://app.sourcima.com/company) and compatible AI assistants. Eligible suppliers with approved RFQ access can also receive relevant manufacturing enquiries and submit quotations through the platform.

### For buyers and procurement teams

Buyers can search for custom manufacturers, explore and compare supplier profiles, and identify suitable manufacturing partners based on their project requirements. Through the Sourcima platform, buyers can upload 3D CAD models and technical drawings, specify part requirements, create and submit RFQs (Requests for Quotations), receive and compare supplier quotations, and manage their sourcing workflow.

### Six core manufacturing technologies

Sourcima supports supplier discovery and custom part sourcing across six core [manufacturing technologies](https://sourcima.com/services):

- [CNC Machining](https://sourcima.com/services/cnc-machining)
- [Sheet Metal Fabrication](https://sourcima.com/services/sheet-metal-fabrication)
- [Injection Moulding](https://sourcima.com/services/injection-moulding)
- [Industrial 3D Printing (Additive Manufacturing)](https://sourcima.com/services/additive-manufacturing)
- [Die Casting](https://sourcima.com/services/die-casting)
- [Profile Extrusion](https://sourcima.com/services/profile-extrusion)

The public MCP integration extends Sourcima's supplier discovery capabilities to compatible AI assistants. It provides read-only access to public manufacturer information; supplier account management, CAD uploads, RFQ submission and quotation management take place on the Sourcima platform, not through the public MCP tools.

## Connect to Sourcima

| Setting | Value |
| --- | --- |
| MCP server URL | `https://app.sourcima.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None for the public read-only tools; service access controls and limits apply |
| Server name | `sourcima-public-directory` |
| Server version | `1.0.0` |

The server is hosted by Sourcima. **No local installation, API key, database download or server deployment is required.** This repository provides integration documentation, not the server implementation.

### AI assistants and MCP clients

For the latest Sourcima connection options, visit [AI Integrations](https://app.sourcima.com/company/ai-integrations).

- **ChatGPT:** where custom remote MCP apps/connectors are supported, create a custom connection with the server URL above and no authentication. Availability depends on your account and workspace settings. This repository does not imply approval or listing in the ChatGPT app directory.
- **Claude:** where remote custom connectors are supported, add the server URL as a custom connector.
- **Cursor:** add the following configuration to your MCP settings (for example, `.cursor/mcp.json`).
- **Other MCP clients:** use the same URL with Streamable HTTP if the client supports remote MCP servers. Check the client's documentation; not every AI assistant supports custom remote MCP.

```json
{
  "mcpServers": {
    "sourcima": {
      "url": "https://app.sourcima.com/mcp"
    }
  }
}
```

For VS Code clients using the `.vscode/mcp.json` format:

```json
{
  "servers": {
    "sourcima": {
      "type": "http",
      "url": "https://app.sourcima.com/mcp"
    }
  }
}
```

## Manufacturing supplier discovery tools

| Tool | Purpose |
| --- | --- |
| `get_available_filters` | Discover valid manufacturing capabilities, processes, materials, certifications, countries and other filter values. |
| `search_suppliers` | Search the public supplier database with supported filters and pagination. Returns supplier cards, matching totals and profile links. |
| `get_supplier_profile` | Retrieve a public manufacturer profile by company UUID, including available capabilities, certifications, website and general company contact information. |

All three tools are read-only. They do not submit RFQs, modify accounts or access private supplier information.

See the [complete tool reference](docs/tools.md) for input parameters and validation rules.

## AI-powered manufacturing supplier search use cases

Use the Sourcima MCP server for targeted manufacturer discovery and supplier research from a compatible AI assistant:

- **Precision engineering and CNC supplier search:** find CNC machining companies by country, supported machining processes and publicly listed quality certifications.
- **Medical device manufacturing sourcing:** identify manufacturers with a relevant ISO 13485 certification filter and the required production capabilities.
- **Aerospace supplier discovery:** search for manufacturers with relevant aerospace quality certifications and processes, where supported by the live filter catalogue.
- **Custom part and prototype sourcing:** discover injection moulding, sheet metal fabrication, industrial 3D printing, die casting and profile extrusion suppliers based on manufacturing requirements.
- **Supplier qualification and comparison:** retrieve public manufacturer profiles, compare listed capabilities and follow direct profile links to investigate potential suppliers.

Sourcima provides structured supplier discovery rather than relying on a general web search alone. Use the live filter catalogue to resolve supported values and verify suitability and certification status directly with the manufacturer.

## Example supplier search

Ask your connected AI assistant:

> Find five UK CNC machining suppliers. Include their locations, capabilities, certifications and direct Sourcima supplier profile links.

First discover the available filter tokens with `get_available_filters`:

```json
{"category":"capability","limit":50}
```

Then call `search_suppliers` with the appropriate tokens:

```json
{
  "country": ["gb"],
  "capability": ["cnc-machining"],
  "page": 1,
  "pageSize": 5
}
```

Use a returned `companyId` with `get_supplier_profile` to retrieve more public details.

For ISO 9001, ISO 13485, AS9100 or other certification searches, look up the current supported certification values first. Do not guess filter slugs. The `q` field searches company names, not general manufacturing requirements.

More [example tool arguments](examples/) are available in this repository.

## Supplier database and manufacturing sourcing

The public directory supports structured searches across available:

- Manufacturing capabilities and production processes
- Countries and company locations
- Materials and material families
- Finishing processes
- Industries and certifications
- Manufacturer types and company sizes

Available filters and supplier coverage can change. Supplier-reported capabilities and certification information should be confirmed directly with the manufacturer. Sourcima does not independently audit every certification or guarantee suitability for a particular project.

Browse the [manufacturing supplier database](https://sourcima.com/supplier-database) or [search the public directory](https://app.sourcima.com/company) directly.

## MCP Registry metadata

The [server.json](server.json) file describes the hosted remote server for MCP Registry publishing. The proposed registry identifier is `io.github.sourcima/supplier-database`. This repository alone does not register the server with the official registry or any AI provider's directory.

## Licensing and commercial permissions

Copyright © 2026 Sourcima Ltd.

**This is a public documentation repository, not an open-source release of the Sourcima application or a commercial licence to the supplier database.**

Original documentation is licensed under [CC BY-NC-ND 4.0](LICENSE). Commercial reuse of licensed documentation and sharing adapted versions require separate permission unless otherwise permitted by law. Configuration examples and registry metadata may be used as necessary for authorised client connections and accurate integration listings.

The documentation licence does not extend to the hosted service, proprietary software, supplier database, supplier records or branding. Ordinary business supplier discovery is distinct from commercial exploitation of the database.

Sourcima does not grant permission through this repository for bulk extraction, systematic harvesting, resale, commercial redistribution, creation of competing directories or data products, systematic collection for AI training or persistent retrieval datasets, or circumvention of technical safeguards. Separate authorisation is required where applicable. Service use remains governed by the [Terms of Service](https://sourcima.com/terms) and applicable law.

**Commercial licensing and permissions:** [support@sourcima.com](mailto:support@sourcima.com).

Read the [full licensing and supplier data-use notice](docs/licensing-and-data-use.md), including permitted sourcing use, attribution, commercial permissions, AI data use and enforcement.

## Security and updates

- [Security policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Tool reference](docs/tools.md)
- [Example requests](examples/)

## Official links

- Website: https://sourcima.com
- Supplier database: https://sourcima.com/supplier-database
- Public manufacturer directory: https://app.sourcima.com/company
- AI integrations: https://app.sourcima.com/company/ai-integrations
- Remote MCP endpoint: https://app.sourcima.com/mcp

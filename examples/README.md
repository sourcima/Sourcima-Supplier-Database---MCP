# Example MCP calls

These files contain JSON **argument objects** for the named tools after connecting a compatible MCP client. They are not standalone REST requests.

| Example | Tool |
| --- | --- |
| [01-list-capabilities.json](01-list-capabilities.json) | `get_available_filters` |
| [02-uk-cnc-suppliers.json](02-uk-cnc-suppliers.json) | `search_suppliers` |
| [03-list-certifications.json](03-list-certifications.json) | `get_available_filters` |
| [04-london-cnc-radius.json](04-london-cnc-radius.json) | `search_suppliers` |

To search for a specific certification, discover its current slug first and add it to the `certification` array. To retrieve a supplier profile, pass the actual returned `companyId` to `get_supplier_profile`.

Example prompts for a connected AI assistant:

- Find five UK CNC machining suppliers and include direct profile links.
- Find five CNC machining suppliers within 50 km of London, nearest first.
- Find manufacturers that offer both CNC milling and CNC turning, using `matchModes.process = all` after discovering both process tokens.
- Discover the available ISO 13485 certification filter, then find relevant manufacturers.
- Compare public manufacturing capabilities and general company contact information for selected suppliers.

The radius example targets the production schema documented on 7 December 2026. Clients with older schemas may need to refresh their tools. See the [tool reference](../docs/tools.md) for validation and implementation limitations.

No example contains real supplier records or fabricated results.

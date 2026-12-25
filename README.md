# DPIA Platform — Core Application (BOT421)

DPIA is a multilingual platform that connects people with professionals and businesses according to their geographic area, professional domain and service category, and supports the digital management of those businesses. Website: [dpia.site](https://dpia.site).

## Objectives

- Help users discover professionals and businesses by postal code, professional domain and category.
- Give every professional and business a microsite, publications and a multimedia portfolio.
- Organize product catalogs, commercial records, suppliers, pricing and cost history.
- Let clients schedule appointments and leave reviews for completed services.
- Provide secure accounts, notifications, messaging and payment integrations.
- Support AI-assisted business preparation and catalog workflows through companion services.

## Platform architecture

BOT421 is the core web application of the DPIA ecosystem. It manages user accounts, geographic and professional context, publications, microsites, catalogs and commercial interactions.

| Component | Responsibility |
| --- | --- |
| BOT421 (private) | Core application, domain data, user experience and commercial workflows |
| [DPIA Agents](https://github.com/mauriciodioli/ms-dpia-agents) | AI planning, tool execution and background workflows |
| [DPIA B2B](https://github.com/mauriciodioli/dpia-scraping-b2b) | Business research and preparation workflows |

## Author

**Mauricio Dioli**

# DPIA Platform — Engineering Portfolio

DPIA is a multilingual, geographically contextual platform for professional discovery, digital business management and AI-assisted commercial workflows. [Platform website](https://dpia.site).

## Microservices, infrastructure and security

The DPIA ecosystem uses a microservices architecture with Dockerized services on AWS, Nginx reverse proxy and HTTPS/TLS at the public edge. Security includes authenticated user workflows, service authorization, signed internal requests, transactional database access and controlled provider credentials.

This describes the platform architecture; live infrastructure and security effectiveness have not been independently audited for this README. Internal addresses, credentials and deployment secrets are intentionally omitted.

## Platform architecture

The private BOT421 application is the core web application of the DPIA ecosystem. It manages user accounts, geographic and professional context, publications, microsites, catalogs and commercial interactions. Separate services provide agent orchestration and business research.

| Component | Responsibility |
| --- | --- |
| BOT421 (private) | Core application, domain data, user experience and commercial workflows |
| [DPIA Agents](https://github.com/mauriciodioli/ms-dpia-agents) | AI planning, tool execution and background workflows |
| [DPIA B2B](https://github.com/mauriciodioli/dpia-scraping-b2b) | Business research and preparation workflows |

## Current functional scope

- Contextual discovery by geography, professional domain and category, with multilingual content.
- Professional and business microsites, publications and multimedia portfolios.
- Product catalogs, commercial records, supplier and resource relationships, pricing and cost histories.
- Appointment scheduling and reputation workflows.
- Authentication, notifications, messaging and payment integrations.
- AI-assisted business preparation and catalog workflows through companion services.
- Transactional persistence, database migrations, automated tests and containerized deployment.

## Engineering stack

Python, Flask, SQLAlchemy, MySQL, Redis, Jinja2, JavaScript, Docker, AWS and external API integrations. The application is organized into domain modules, routes, services, models and presentation assets.

## Architecture at a glance

```mermaid
flowchart TD
    U[Web and mobile users] --> N[Nginx / HTTPS]
    N --> C[DPIA core application]
    C --> D[(MySQL)]
    C --> A[DPIA Agents]
    C --> B[DPIA B2B]
    A --> R[AI providers and tools]
    B --> E[Business research sources]
```

## Project access

This repository serves as a public portfolio for the DPIA platform. The architecture and features above describe the current ecosystem, not necessarily the source files in this repository. The current core application remains private. Companion services are linked above. The platform is under active development; some cross-service workflows remain conditional or incomplete.

**Author:** Mauricio Dioli

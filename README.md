# WXCC Supervisor Administration

**A native administration widget for the Cisco Webex Contact Center Supervisor Desktop.**

`v0.3.11` · `Developer Preview` · `Proof of Concept` · `Vanilla JavaScript`

> [!WARNING]
> **Developer version — example implementation only.**
>
> This project is a proof of concept intended to demonstrate what is possible with the Webex Contact Center Desktop SDK and Configuration APIs. It is not a finished product, a production-ready solution, or an official Cisco-supported application.
>
> **Users must review, modify and adapt the source code themselves** to their own environment, requirements, security policies and API contracts before deployment. The user is responsible for validation, testing, hosting, maintenance and any changes made through the widget. Use a dedicated test tenant first. Do not deploy this example unchanged into production.
>
> The implementation is provided as an example, without any guarantee of functionality, compatibility, security or ongoing support.

## Overview

<img width="1304" height="594" alt="image" src="https://github.com/user-attachments/assets/57396ab3-4a0f-479b-853e-3bbdb0b098b5" />

<img width="1299" height="614" alt="image" src="https://github.com/user-attachments/assets/e0da7f8b-4b1a-4fdf-b0a2-834bdc7b395a" />


WXCC Supervisor Administration explores how selected contact center configuration tasks can be made available directly inside the Supervisor Desktop. Instead of building a separate administration portal, the example embeds a native Web Component into a custom Desktop Layout and uses the existing supervisor session to communicate with regional Webex Contact Center APIs.

The goal is to demonstrate a streamlined administration experience that respects the signed-in supervisor's access rights, without introducing a separate authentication flow or backend service.

## Features

- **Native Desktop integration:** uses the Webex Contact Center Desktop SDK and Desktop STORE context.
- **Dynamic permissions:** discovers active Supervisor User Profiles, reads ACLs and evaluates Resource Collections.
- **Scoped administration:** distinguishes read and edit permissions, as well as `ALL` and `SPECIFIC` object access.
- **Configuration editors:** dedicated graphical editors for Business Hours and Global Variables.
- **On-demand data loading:** configuration resources are retrieved when needed.
- **Webex-inspired UI:** local SVG icons, original headset emblem, light/dark theme synchronization and German/English localization.
- **Clean interface:** diagnostics and technical status controls are hidden by default.
- **Static API baseline:** the included OpenAPI specification is bundled locally; automatic schema downloads are disabled.
- **No additional backend, proxy or OAuth integration:** requests use the current supervisor's SDK token.

## Current implementation status

| Area | Status |
| --- | --- |
| Business Hours | Graphical CRUD editor |
| Global Variables | Graphical CRUD editor |
| Teams, Sites, Skills and other mapped configuration resources | Read/list support, subject to permissions and API availability |
| Resource Collections and Supervisor ACL | Discovery and permission evaluation |
| Flow, Subflow and Custom Function editors | Not implemented |
| Full Configuration API CRUD coverage | Not implemented |

An ACL entry granting `EDIT` does not mean a corresponding editor has already been implemented. Actual module visibility and operations depend on the tenant, current profile, available API mappings and Cisco's authorization decisions.

## How it works

```mermaid
flowchart TD
    A[Webex Contact Center Supervisor Desktop] --> B[Desktop SDK and STORE context]
    B --> C[Native administration web component]
    C --> D[Regional Configuration APIs]
    D --> E[Supervisor profiles and ACL]
    D --> F[Resource Collections]
    E --> G[Permission-aware UI]
    F --> G
    G --> H[Explicit user-requested operations]
    H --> D
```

The widget uses the signed-in supervisor's token and dynamically resolves the organization and region. No tenant-specific agent or profile IDs need to be hardcoded.

### Permission model

| Permission | Meaning in the example |
| --- | --- |
| `VIEW` | Read access |
| `EDIT` | Candidate edit access for supported operations |
| `ALL` | All objects within the applicable resource scope |
| `SPECIFIC` | Only assigned object IDs |
| Unknown or unsupported | Conservative fallback; no inferred write permission |

Only active profiles of type `SUPERVISOR` are considered. `ADMINISTRATOR_ONLY` profiles are excluded. When current-user assignment cannot be verified and exactly one eligible supervisor profile is visible, its ACL is used as a UI candidate, not as proof of the user's own assignment. Cisco authorizes each explicitly requested operation using the personal supervisor token. Ambiguous profile selection falls back to read-only behavior.

The widget is not an authorization boundary and must never be treated as a replacement for server-side access control. It does not perform automatic write probes. Conflict checks before updates are best-effort and do not provide atomic concurrency protection.

## Getting started

### Prerequisites

- Cisco Webex Contact Center test tenant and a Supervisor Desktop account.
- Appropriate access to configure a custom Desktop Layout.
- Node.js 22 or later and npm.
- HTTPS static hosting under your control.
- Access to the current Cisco Desktop SDK and Configuration API documentation.

### 1. Review and adapt the source

Before building, inspect the resource mappings, permission model, editor payloads, bundled API schema and regional endpoint configuration. Adapt them to your environment. Verify all relevant SDK, API, CORS and CSP requirements.

### 2. Install, test and build

From the repository root:

```bash
npm install
npm run lint
npm test
npm run build
```

Review dependency versions and the generated lockfile. Use `npm ci` for reproducible subsequent installations once a valid lockfile is available.

The expected build output is:

```text
dist/wxcc-supervisor-admin.js
```

`npm run preview` starts a local static preview server, but it does not reproduce an authenticated Supervisor Desktop session.

### 3. Host the widget

Upload your own successfully built JavaScript bundle to an HTTPS server you control. Do not rely on an example or third-party hosting URL for production use.

### 4. Integrate with the Desktop Layout

Use [`desktop-layout/supervisor-page.fragment.json`](desktop-layout/supervisor-page.fragment.json) as a starting point. It is a navigation/page fragment, not a complete Desktop Layout.

- Back up your existing layout.
- Replace the example script URL with your own HTTPS URL.
- Merge the navigation and page definitions into your existing layout; preserve unrelated widgets and settings.
- Verify the STORE bindings and layout syntax against your own environment.
- Assign the modified layout to a test supervisor and validate read and write operations individually.

The component configuration inside the page's container is similar to the following:

```json
{
  "comp": "wxcc-supervisor-admin",
  "script": "https://your-host.example/widgets/wxcc-supervisor-admin.js",
  "properties": {
    "agentId": "$STORE.agent.agentId",
    "agentEmail": "$STORE.agent.agentEmailId",
    "agentName": "$STORE.agent.agentName",
    "darkMode": "$STORE.app.darkMode",
    "region": "$STORE.app.datacenter",
    "orgId": "$STORE.agent.orgId"
  }
}
```

> [!NOTE]
> This is a component configuration snippet only. Use the supplied container-based page fragment for the full integration structure. No static supervisor profile ID or agent ID is required.

## Diagnostics and maintenance

The normal UI hides the diagnostic navigation, technical status indicators and manual permission-refresh control. For development or troubleshooting, set `data-debug="true"` on the widget element to restore these controls. Remove the attribute to return to the clean UI.

Never publish raw HAR files, tokens, authorization headers, session cookies or tenant-specific configuration data in GitHub issues. Sanitize diagnostic material before sharing it.

## Project structure

```text
src/                 Web component, SDK integration, API client and permissions
schemas/             Bundled OpenAPI specification
scripts/             Build, validation and inventory utilities
tests/               Automated unit and regression tests
desktop-layout/       Example Desktop Layout fragment
docs/                Technical documentation and historical development notes
```

Some historical documentation describes superseded behavior. In particular, automatic OpenAPI schema updates are disabled in the current widget.

## Development roadmap

Potential extensions for developers include additional resource-specific CRUD editors, improved profile-assignment verification, expanded operation-level permission handling, accessibility testing and broader regional/browser validation. These are possible directions, not commitments or guaranteed features.

## Useful resources

- [Webex Contact Center Developer Documentation](https://developer.webex.com/webex-contact-center/docs)
- [Resource Collection List API](https://developer.webex.com/webex-contact-center/docs/api/v1/resource-collection/list-resource-collections)
- [Resource Collection Detail API](https://developer.webex.com/webex-contact-center/docs/api/v1/resource-collection/get-specific-resource-collection-by-id)
- [Example deployment notes](docs/deployment.md)
- [Manual acceptance tests](docs/manual-acceptance-tests.md)

## Important disclaimer

This repository is an independent developer example demonstrating possible integrations with Cisco Webex Contact Center. It is not an official Cisco product, is not endorsed or supported by Cisco as an application, and is not intended to replace Control Hub or official administration tools.

Every user must independently review, customize, secure, test and maintain the implementation. API behavior and SDK compatibility may change. The example must not be used as evidence of production readiness or regulatory compliance.

Cisco and Webex are trademarks of their respective owners. The headset emblem in the widget is an original illustrative symbol, not an official Cisco logo. Before publishing or redistributing the repository, verify the applicable rights and license terms for the source, dependencies and bundled API specification.

---

**Built as a developer example to explore what is possible inside the Webex Contact Center Supervisor Desktop.**

# Rent My Card — Card Request Management

A card-rental request and fulfilment web application with separate customer and cardholder workspaces. The code includes request handling, receipts, featured offers, notifications and support components.

## Features / application areas

Customer and cardholder dashboards; request tables and action dialogs; receipt upload, preview and download; customer image-view dialog; pricing/benefits sections; notifications; chatbot and WhatsApp support. Validate identity, payment, regulatory and fraud controls before operating a live card-related service.

## Technology stack

React, TypeScript, Vite, Supabase integration, Tailwind CSS, Radix UI.

## Getting started

### Prerequisites

- Node.js 20 or a version compatible with the repository lockfile
- npm
- Git
- Required backend/database and external-service accounts for any enabled integrations

### Install dependencies

```bash
git clone https://github.com/Dev-raj3868/Rent-My-Card.git
cd Rent-My-Card
npm install
```

### Run locally

```bash
npm run dev
```

### Build

```bash
npm run build
```

Check the package manifest and project configuration for exact scripts, environment variable names and deployment settings.

## Environment and security

- Keep secrets in a local environment file or a hosting-provider secret store; never commit real credentials.
- Use synthetic data during development and avoid exposing patient, identity, payment or customer records.
- Enforce server-side authentication, authorization and input validation.
- Verify AI-generated or predictive outputs before using them in consequential decisions.
- Test external services and email/payment workflows in a sandbox before enabling production traffic.

## License

All rights are reserved. See [LICENSE](./LICENSE) for viewing and evaluation restrictions.

## Author

**Dev Raj** · [GitHub](https://github.com/Dev-raj3868)

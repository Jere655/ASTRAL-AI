# Installation and deployment

## Current status

Installation and deployment instructions are pending review of the actual Base44 export. No build command, framework, or hosting compatibility is assumed yet.

## Planned deployment review

The intended hosting approach is to evaluate:
- **Netlify** for the frontend, if the exported frontend is compatible.
- **Render** for backend services, if the export contains a separately deployable backend and it is compatible.

The final hosting plan may change depending on the generated project structure and Base44 services.

## Before deployment

- Inspect the exported ZIP and identify all application components.
- Confirm build and start commands from the actual project files.
- Configure environment variables in the hosting provider's dashboard.
- Confirm authentication, database, CORS, and API routing.
- Test production behavior before sharing the public URL.

## Security

Never upload a real `.env` file or credentials to GitHub. Use the hosting platform's secret manager for production values.

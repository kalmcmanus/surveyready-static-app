# SurveyReady Azure Static Web App

This is a single-page static web application built from the uploaded Legent peri-operative environmental policy.

## Files

- `index.html` — complete application
- `staticwebapp.config.json` — Azure Static Web Apps configuration

## Azure Static Web Apps deployment settings

Use these values when creating the Azure Static Web App from GitHub:

- App location: `/`
- API location: leave blank
- Output location: leave blank
- Build preset: Custom or No framework

## Current storage model

The app stores readings and variances in browser `localStorage`.

This is acceptable for demo, prototype, local testing, and static workflow validation. For production or multi-user use, connect the app to one of these:

- Azure Functions + Azure Table Storage
- Azure Functions + Cosmos DB
- Azure SQL
- Dataverse
- SharePoint Lists through Microsoft Graph

## Production hardening still needed

- Entra ID authentication
- role-based access control
- centralized database
- immutable audit trail
- record retention rules
- export governance
- policy version tracking
- read-only surveyor mode

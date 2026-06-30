# CarrageenPact
> Contract lifecycle management for carrageenan supply agreements between ocean farmers and food manufacturers

CarrageenPact is an early-stage prototype built for the niche but real pain point where seaweed farmers and food or pharma buyers negotiate and maintain carrageenan (E407) supply contracts. The concept covers the full agreement lifecycle — from initial terms through batch delivery — with a focus on keeping certification status and yield thresholds visible before they become emergencies.

## Features
- Create and track supply contracts between carrageenan farmers and buyer organizations
- Monitor E407 certification windows and surface upcoming expiration dates
- Trigger alerts when batch yield reports fall below contracted minimum thresholds
- Centralize shipment and compliance documentation against each contract record
- Flag certification gaps that would block customs clearance in US or EU markets

## Integrations
FDA GRAS database and EU food additive registry lookups are planned and partially scaffolded to validate certification status at contract check-in points. Neither integration is fully wired up in the current prototype.

## Architecture
The project is a single-application prototype structured around contract and batch-record data models. Business logic for threshold alerts and certification window tracking is handled in-process rather than through separate services. No persistent production database is configured at this stage.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT
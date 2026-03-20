# Archeyo — Archaeological Data Platform

> Modern cloud platform for archaeological fieldwork data management, replacing legacy Access databases.

![Archeyo Dashboard](screenshot.png)

## What is Archeyo?

Archeyo is a modern, multi-tenant SaaS platform for archaeological firms to manage excavation data. It bridges the gap between field data collection (QField/QGIS) and post-excavation processing, replacing outdated Microsoft Access workflows.

### Key Features

- **📊 Project Dashboard** — Real-time overview of excavations: trenches, features, finds
- **🤖 AI Determination** — Automated artifact identification from photos (material, period, dimensions)
- **🔗 QFieldCloud Sync** — Seamless integration with QField/QGIS for spatial data
- **📱 Mobile-first** — iOS & Android support for fieldwork on phone/tablet
- **📋 SIKB0102 Export** — Generate standardized Dutch archaeology packing slips (pakbon)
- **👥 Multi-tenant** — Each archaeological firm gets their own isolated environment
- **📷 Photo Management** — Upload, browse, and AI-enrich excavation photos

### Archaeological Hierarchy

```
Project → Trench (Werkput) → Level (Vlak) → Feature (Spoor) → Fill (Vulling) → Find (Vondst)
```

### AI Capabilities

- **Determination**: Identify artifact type, material, and period from photos
- **Measurement**: Auto-detect dimensions using scale reference
- **Classification**: Match against ~30 reference taxonomies (material, color, period, culture, etc.)
- **Confidence scoring**: High confidence = auto-accept, low = flag for specialist review

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile | Expo / React Native |
| API | Node.js + TypeScript + Express |
| Database | PostgreSQL + PostGIS |
| Storage | Azure Blob Storage |
| AI | Azure AI Vision + OpenAI Vision |
| Auth | Multi-tenant with tenant isolation |
| Infra | Azure Container Apps |
| GIS | QFieldCloud API integration |

## Running the Mockup

```bash
npx serve -s .
# Open http://localhost:3000
```

## Status

🏗️ **Early stage** — UI mockup / proof of concept

First target customer: IDDDS Archeologie

## Data Standard

Based on [SIKB0102](https://www.sikb.nl/datastandaarden/sikb0102) — the Dutch standard for archaeological data exchange (pakbon format).

---

*Built with 🏺 by Ruben Neuteboom*

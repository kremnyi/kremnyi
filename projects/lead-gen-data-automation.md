---
title: "Data automation & lead-gen systems"
url: "https://kremnyi.com/projects/lead-gen-data-automation"
description: "Data platforms and scraper operations for B2B lead generation, enrichment, deduplication, and reporting."
author: "Bohdan Kremnyi"
---

# Data automation & lead-gen systems

> Published at [kremnyi.com/projects/lead-gen-data-automation](https://kremnyi.com/projects/lead-gen-data-automation).

Data platforms and scraper operations for B2B lead generation, enrichment, deduplication, and reporting.

## Delivery challenge

Scrapers had to keep 7M+ records usable through target-site changes, proxy failures, migrations, and CRM syncs.

## My role

Coordinated scraper stability, data quality fixes, AWS/server migrations, database updates, client handoffs, and reporting workflows.

## What shipped

- Pipelines that scraped 7M+ records and processed 1M+ B2B leads
- CRM enrichment and deduplication, synced to Pipedrive
- Looker Studio reporting
- Survived server migrations and repeated client handoffs
- Source-account and blocklist operations so the fleet survived site and access changes
- Company names cleaned by a client-trained GPT model
- 5 Celery scraper workers: premium accounts by day, free accounts off-hours on separate proxy IPs
- Blocklist synced from the Smartlead API every 2 hours
- Scrapers moved from AWS to DigitalOcean

## Delivery scale

**Published scale:** 600+ hours • 300+ tasks • 11 contributors

Team mix: 5 backend, 2 frontend, 2 UI/UX, 1 DevOps, 1 QA.

**First MVP:** 2024

**Customer market:** Germany

## Technology

Python, Django, AWS, nginx, Docker, PostgreSQL, web scraping, database sync, CSV exports, Pipedrive, Looker Studio, Celery, DigitalOcean, GPT, geocoding API, Smartlead API

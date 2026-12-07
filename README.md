# Manchester Met Open Day Guide

A responsive, single-file HTML prototype for the Open Day kiosk and mobile experience.

## Run locally

Open `index.html` in a modern browser. No build step or dependencies are required.

## Deploy to Netlify

Import this repository into Netlify as a new site. The included `netlify.toml` sets the repository root as the publish directory; no build command is required. The root `index.html` is the entry point.

## Prototype notes

- Kiosk and mobile preview switcher
- New-visitor multi-select activity dropdown with search and categories
- Sample itinerary and route/map views
- Pre-booked visitor home and simulated departure reminder
- Simulated kiosk-to-phone transfer code
- Simulated phone-to-kiosk transfer using a short typed code (no camera needed)

Schedule data, route geometry, reminder behaviour, and both transfer directions are demonstration-only. The phone-to-kiosk example code is `482913`. These features are not connected to live MMU event, booking, mapping, or notification systems.

This is a recreation based on the provided reference screenshots and written design direction because the original deployed prototype's source files were not available.
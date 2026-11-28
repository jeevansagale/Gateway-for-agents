# GridMind — Unified AI-Assisted Energy Management System

> Project context consolidated from prior owner discussions. The old implementation was described as far gone and the project was being rebuilt around a single coherent artifact. Reinspect the current workspace before editing.
>
> Previously reported local workspace: `/home/Primo/Documents/Projects/Indruleka-Hackathon`.
> Previously reported Render URL: `https://eco-home-z0i8.onrender.com/#`. Treat deployment state as unverified.

## Product identity

GridMind is an AI-powered Energy Management System for simulated campuses and buildings. It is not intended to be a generic green-energy landing page, a generic SaaS dashboard, or a dark cyberpunk analytics site.

It should let a user understand, optimize, simulate, compare, and explain energy decisions using transparent assumptions and traceable data.

## Core workflow

**FORECAST -> OPTIMIZE -> SIMULATE -> COMPARE -> EXPLAIN**

1. Forecast load, renewable generation, and relevant operating conditions.
2. Optimize dispatch and flexible energy decisions.
3. Simulate system behavior over time.
4. Compare a baseline / business-as-usual case against optimized scenarios.
5. Explain the outcome, assumptions, trade-offs, and provenance.

## Domain model

The system context includes:
- Campuses and buildings
- Electricity demand / load
- Solar PV generation
- Battery energy storage systems (BESS)
- EV charging
- Flexible / shiftable loads
- Weather inputs
- Grid imports and exports where modeled
- Grid carbon intensity / emissions
- Tariffs and electricity cost

Do not invent physical assets, tariffs, weather, grid values, or measured campus demand. Simulated values must be labeled as simulated.

## Design constitution

### Visual direction

- Warm white, blush, coral, deep violet, and lavender.
- Typography: Sora / Manrope / IBM Plex Mono.
- No generic environmental green palette.
- No black-and-gold or dark cyberpunk aesthetic.
- No glassmorphism, generic AI blobs, or stock-photo-first layout.
- The interface should feel like an engineered energy instrument: legible, precise, distinctive, and coherent.

### Domain color tokens

| Domain | Color |
|---|---|
| Solar | `#E6A24A` |
| Battery | `#8976B9` |
| Grid | `#7187B8` |
| Building | `#E58E99` |
| EV | `#7CA6A2` |
| Renewable | `#83A58E` |
| Carbon | `#A77A9B` |

Use these tokens consistently for domain semantics, not as arbitrary decoration.

## Technical direction recorded

- Backend: FastAPI with versioned `/api/v1/*` endpoints.
- Frontend: React 19 + TypeScript SPA.
- Runtime / delivery: Dockerfile; deployment target previously discussed as Render.
- Validation: Pydantic v2.
- Energy / solar: pvlib and explicit PV modeling.
- External data allowlist discussed: NASA POWER, Open-Meteo, Copernicus, CEA, and MSEDCL.
- Tariff and carbon context: MERC / MSEDCL tariffs and Scope 2 accounting.
- System components: BESS, EV charging, flexible loads, simulator, BAU baseline, and optimizer.

These are recorded design choices / plans. Verify the present code and installed dependencies before assuming they are implemented.

## Data integrity constitution

- Every externally sourced value needs source, timestamp / period, unit, location, and retrieval provenance where available.
- Show provenance and confidence / limitation banners to users.
- Never silently substitute missing real data with fabricated values.
- Distinguish observed, forecast, modeled, and simulated values.
- Validate 24-hour demand CSV inputs and reject malformed or ambiguous time series.
- Use city presets discussed by the owner: Pune, Bengaluru, Mumbai, Delhi, Hyderabad, Chennai.
- Record data assumptions and calculation versions for reproducibility.
- Do not claim regulatory compliance without checking current applicable standards and tariff documents.

## User and request handling

A previous design requirement specified:
- Use localStorage key `gridmind_user_id`.
- Send it as `X-User-Id` for relevant requests.

Verify this remains the intended auth / identity model. Do not introduce a more permissive identity mechanism without the owner's approval.

## Engineering expectations

- Keep the app a coherent single product / artifact rather than splitting responsibilities into unrelated demos.
- Maintain clear API contracts and validation.
- Guard against invalid input and edge cases.
- Preserve provenance in API responses and UI.
- Include reproducible simulation and comparison logic.
- Test both numerical correctness and UI behavior.
- Keep the agreed design constitution intact unless the owner explicitly changes it.

## Current status

A major rebuild was planned because the prior repository / implementation was considered too far gone. The exact current commit, running state, and completed feature set are unknown. Inspect the local workspace and remote repository before stating progress.

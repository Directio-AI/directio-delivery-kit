# Client space template

What we use with each client, from the first call through operations. Copy it per client with `scripts/new-client.sh`.

**Golden rule:** a client's data and documents never enter this repository. Each client's copy lives outside the repo (in the project's shared folder or in the client's own repo). See `policy/data-classification.en.md`.

## What it contains

| File | Purpose | When |
|---|---|---|
| `ficha-cliente.md` | What we know, where it came from and what is missing. Process map with an AI-fit score. | Before and after each meeting |
| `diagnostico-area.md` | Goals, candidate processes, constraints and dependencies; reused when onboarding champions. | When onboarding or updating an area |
| `diagnostico-champion.md` | Detailed map, AI starting point and conditions for the first practice. | Before training each champion |
| `mapa-proceso.md` | Comparative as is/AI diagram, human review, exceptions and [C]/[I]/[P] marks. Editable source and export criteria. | Part of every diagnostic |
| `solicitud-datos.md` | What we ask the client for, including a client-side AI account or API key. | When closing the first meeting |
| `escenario-sintetico.md` | How to build fictitious test data so work can start without waiting for the client. | From day 1 |
| `propuesta-piloto.md` | Pilot with baseline, KPI, autonomy level and what is out of scope. Includes the data register. | When proposing |
| `implementacion.md` | Task ownership, deployment, checks and follow-up. | Before training and on every change |
| `adopcion.md` | First session script, first wins per role and the "Empieza aquí" (start here) page. | After deployment checks |
| `capacitacion-champions.md` | Six sessions using the person's process and follow-up through the AI Companion Guide. | After the task is deployed and verified |

## How to use it

1. `scripts/new-client.sh <client> [destination]` copies Spanish templates and creates `escenario-SINTETICO/` outside this repository. Read the scenario guide here; it is not copied. For multiple areas or champions, duplicate their profiles within the client's authorized space and keep references and versions.
2. Fill in the client profile and area diagnostic. Mark each fact **[C] confirmed**, **[I] inferred** or **[P] pending**, with source and date; assign owners to pending items.
3. Complete area and champion visual maps using `mapa-proceso.md`: current process, AI intervention and human review. Insert the figures at the start of each profile, with editable source, legible export and [C]/[I]/[P] traceability. For multiple processes, duplicate the map with unique names and update references. If the area is already diagnosed, verify and reuse its current version.
4. Prepare the pilot proposal, synthetic scenario with answer key and first template. Verify the individual diagnostic's starting conditions.
5. Directio configures and tests the task in the approved environment. Complete the [deployment record](implementacion.en.md) with evidence. Pending real data access, deploy a synthetic pilot disconnected from real sources.
6. Start practice and the Companion Guide only on that verified version. The team learns to direct and review the task. Directio implements changes.
7. With the necessary approvals, measure operations against baseline. Agree to continue, fix or stop. Update the map and record as the process changes. Report synthetic results separately.

Deliverables for Latin American clients are in Spanish only. The file names stay in Spanish because those are the copies the client sees; the Spanish files are the originals.

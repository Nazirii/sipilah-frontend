# SiPilah (web)

![A conveyor of e-waste photos, each tagged with the group it belongs to](docs/images/banner.jpg)

Operator screen for a prototype that sorts e-waste by visual similarity: it recognizes an item from a camera or photo and says which bin it goes to.

**Result:** 1st place, Satria Data 2026 (this app was the demo for the final presentation)  
**Team (UGM):** Muhammad Adib Naziri, Radistha, and Andi  
**My role:** built the prototype app (this frontend and the [backend](https://github.com/Nazirii/sipilah-backend)); the recognition method was developed with my team

![Live sorting view](docs/images/live.png)

## Problem

E-waste arrives mixed and unlabeled, and new kinds of items keep appearing. The team's approach groups photos without labels, then recognizes new items by similarity to those groups.

## Screens

| Screen | What the operator does |
|---|---|
| Live camera | items on a conveyor are sorted to a bin; unsure ones go to a check bin |
| Photo | check a single item from a photo |
| Clusters | browse the 22 discovered groups, their photos, handling steps, and quality |

![Cluster overview](docs/images/klaster.png)

## Design decisions

| Decision | Reason |
|---|---|
| Unknown items go to a check bin | a wrong bin is worse than asking a person |
| One capture per item, triggered when an object appears and stops moving | no detector or tracker needed for the prototype |
| Simulation mode when the model is not reachable | the demo keeps working without a GPU or model files |
| Operator can report a wrong group | gives data to review later |

## Tech stack

Vue 3, Vite, no UI library.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev      # http://localhost:5173
npm test
```

Without the backend the app runs in simulation mode with sample data.
To use a running backend with `npm run dev`, copy `.env.example` to `.env.local`.

## Limitations

- A prototype: bin names, handling steps, and hazard levels are examples, not an official procedure.
- The bundled cluster data and sample photos come from the semifinal paper; some values were read from its figures.
- Simulation results are synthetic.

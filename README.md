# Shehar: Open-World Pune (game prototype)

An open-world driving and adventure game prototype set in a geographically accurate Pune. Roads, junctions, one-way streets, signals, building footprints, parks, the river and the metro line are generated from OpenStreetMap data.

| Version | Location | Run |
|---|---|---|
| Browser (Vite + three.js) | [`Shehar/Web`](Shehar/Web) | Deployed on Vercel from this repository (`vercel.json` at the root builds `Shehar/Web`) |
| Unity prototype | [`Shehar/UnityProject`](Shehar/UnityProject) | Open in Unity 2021.3 LTS or newer; see [`Shehar/README.md`](Shehar/README.md) |

Full documentation, controls, data sources and tests: [`Shehar/README.md`](Shehar/README.md) and [`Shehar/Docs`](Shehar/Docs).

**How it was built:** the OpenStreetMap data pipeline, city generation and both front ends (desktop and browser) were built in this repository; see the commit history for how it evolved.

> This repository previously also contained a copy of a third-party face-mask attendance system (credited contributors: Darsh Jain, Ankita Upadhyay, Manav Arya, Asjad Nirban). That code was not written by the repository owner and has been removed; it remains only in git history.

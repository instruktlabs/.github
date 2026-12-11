## Instrukt Labs

**An independent software lab building AI agent tools, 3D apps, games and simulations.**

Much of the code is open source, and what one project teaches goes into the next. AI agents are part of how the work gets done, and some of what the lab makes is for them. Right now it is one person, [Matthew Kissinger](https://github.com/matthew-kissinger). See it all at [instruktlabs.com](https://instruktlabs.com).

**What are you here for?**

| | Start with | Email about |
| --- | --- | --- |
| **I build with AI agents** | [Kiln, Holodeck and construkt](#ai-agent-tools) | [Agent tooling](mailto:matt@instruktlabs.com?subject=AI%20agent%20tooling%20project) |
| **I sell something people customize** | [Shed Builder](#3d-software) | [A 3D configurator](mailto:matt@instruktlabs.com?subject=3D%20configurator%20project) |
| **I'm here to play** | [The games](#games-and-simulations) | [Press, publishing or playtesting](mailto:matt@instruktlabs.com?subject=Games%3A%20press%2C%20publishing%20or%20playtesting) |

**Have a project in mind?** Matt takes contract work: AI agent tooling, 3D configurators, and interactive 3D and web apps. Email **[matt@instruktlabs.com](mailto:matt@instruktlabs.com?subject=A%20project%20for%20Instrukt%20Labs)** with what you make, what you need and when you need it.

### AI agent tools

- **[Kiln](https://kilnstudio.tools)**: build and revise 3D assets with your coding agent. Local MCP server, CLI and SDK; editable source plus GLB export. MIT · [source](https://github.com/instruktlabs/kiln) · [docs](https://kilnstudio.tools/docs/install/) · [npm](https://www.npmjs.com/package/@instruktlabs/kiln)
- **[Holodeck](https://holodeck.kilnstudio.tools)**: a local browser workspace where you and your coding agent build 3D worlds, then walk them. Early prototype, powered by Kiln. MIT code, CC0 bundled assets · [source](https://github.com/instruktlabs/holodeck)
- **[Hosted Kiln](https://kiln.instruktlabs.com)**: Kiln as a remote MCP server. Free, invite-only and deliberately small; ask for access in the Kiln Discord.
- **[construkt](https://github.com/instruktlabs/construkt)**: tells your coding agent where it is running. One MCP tool call returns the machine, how busy it is, the other machines and storage it can reach, who it works for and the local time, in the same shape in every harness. MIT · [source](https://github.com/instruktlabs/construkt) · [npm](https://www.npmjs.com/package/@instruktlabs/construkt)

### 3D software

- **[Shed Builder](https://sheds.instruktlabs.com/)**: a 3D shed configurator for shed dealers to put on their own site. Buyers design a shed on a phone, tablet or desktop and watch the price as they go. The live demo has four fictional dealers and sample prices.
- **[Matter Field](https://instruktlabs.github.io/matter-field/)**: one procedural field for GPU rendering and CPU gameplay queries, with measured CPU/GPU parity. Public preview, MIT · [source](https://github.com/instruktlabs/matter-field)
- **[Three.js Field Grass](https://matthew-kissinger.github.io/threejs-field-grass/)**: interactive TSL grass for Three.js. Deterministic scatter, wind and body wakes on WebGPU and WebGL2. MIT · [source](https://github.com/matthew-kissinger/threejs-field-grass)
- **[Ocean Lab](https://matthew-kissinger.github.io/ocean-lab/)** is in development. Steer a gaff-rigged sloop and see how it handles different seas in an interactive Three.js playground.
- **[Flock Lab](https://matthew-kissinger.github.io/sds-gpu-boids/)**: WebGPU compute flocking. 100,000 sheep simulated on the GPU and checked against a CPU reference. AGPL-3.0 · [source](https://github.com/matthew-kissinger/sds-gpu-boids)

### Games and simulations

Games and sims that test the tools.

- **[Sheepdog Sim](https://sheepdogsim.com/)** is a browser herding game with 25, 75 or 200 sheep. Play solo or invite friends for co-op or shared-flock competition with two to four players. Farm assets made with Kiln. AGPL-3.0 · [source](https://github.com/matthew-kissinger/sds)
- **[ski sim](https://skisim.app/)** is a browser skiing game with 12 trails, freestyle tricks and rails, online time and freestyle rankings, and multiplayer. Assets made with Kiln.
- **[OBJEKT 62](https://objekt62.com/)** is in development. Fly an ornithopter over a 40 km dune sea, salvage what you dare, and get home before the storm. Assets mostly made with Kiln.
- **[Terror in the Jungle](https://vietnamwarsim.com/)** is a playable desktop pre-alpha, also known as Vietnam War Sim. Command a squad across Riverline or practice at the Firebase Gun Range. Runs best on higher-end hardware.
- **[H-7](https://kilnstudio.tools/play/h-7/)**: a pre-alpha mech evacuation-defense demo. Pilot a heavy walker, defend the outpost relay from the swarm and keep the evacuation shuttles flying; start with Training. Desktop only, with a WebGPU-capable browser. Made with Kiln assets.
- **[Goldberg Planet](https://matthew-kissinger.github.io/goldberg-planet/)**: a sandbox demo on a true Goldberg-polyhedron planet. Explore six worlds on foot in Survival or Creative mode; in Survival, craft a Starfarer and leave the planet. WebGPU with WebGL2 fallback. MIT · [source](https://github.com/matthew-kissinger/goldberg-planet)
- **[Falling Sand Alchemy](https://matthew-kissinger.github.io/falling-sand-alchemy/)**: a zen falling-sand game about transmutation. Installable PWA. MIT · [source](https://github.com/matthew-kissinger/falling-sand-alchemy)
- **[Sperm Whale Simulator](https://spermwhalesim.com/)** is a desktop game in development for Steam. Swim with your pod, grow through life stages, and use echolocation to hunt squid and other creatures. [Reveal trailer](https://www.youtube.com/watch?v=2fR5iEitWqo)

**Game activity as of December 11, 2026.** Sheepdog Sim has recorded **22,600+ browser profiles** and **3,900+ online solo finishes**. Ski Sim has recorded **9,400+ profiles** and **25,200+ accepted online runs**. [Counting details](https://instruktlabs.com/#game-activity).

### Get involved

Small, async and real today. Pick whatever fits.

- **Measure a GPU.** Run Matter Field's parity assay on Intel or Apple silicon (or more AMD drivers) and submit the JSON receipt. The Intel and Apple cells are still empty. [Receipt guide](https://github.com/instruktlabs/matter-field/blob/main/docs/RECEIPTS.md) · [hardware-needed issues](https://github.com/instruktlabs/matter-field/issues?q=is%3Aissue+is%3Aopen+label%3Ahardware-needed)
- **Join the Kiln Discord.** Share what you made, get help, or ask for hosted access in #request-access. [discord.gg/fSWVbMdQXK](https://discord.gg/fSWVbMdQXK)
- **Start a discussion.** Questions, ideas and show-and-tell are welcome in GitHub Discussions on [Matter Field](https://github.com/instruktlabs/matter-field/discussions) and [Sheepdog Sim](https://github.com/matthew-kissinger/sds/discussions).
- **Send a fix.** Bug reports with a small repro, docs fixes and small patches are welcome. Start with the [Kiln contributing guide](https://github.com/instruktlabs/kiln/blob/main/CONTRIBUTING.md); each repo's CONTRIBUTING.md says how.

### Contact

[matt@instruktlabs.com](mailto:matt@instruktlabs.com). Replies come when possible; there's no fixed response time.

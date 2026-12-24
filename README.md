## Hi there 👋

I'll never forget the moment computers first gripped my imagination. It was 2005, and I was seven years old, sitting at my aunt's computer, clumsily experimenting with PowerPoint. Suddenly, the program froze. Intrigued but unsure what to do, I called over my cousin Victoria, who declared with authority that a virus had infected the machine. My mind reeled: Could computers get sick like people?

She explained, in the dramatic way only a teenager could, that these viruses were tools of "shadowy hackers" who could do all kinds of things through a computer. To my young self, this was earth-shattering. How could lines of code do that? How could a machine, this box of buttons and beeps, hold such power or vulnerability? That day sparked a lifelong obsession.

A few years later, in 2008, I wrote my first lines of code. I've been using it to explore ideas and tell stories ever since.

These are some of the lineages that run through my work.

## Open source community

I am a co-founder of [**LibreCourseUY**](https://librecourse.uy), which I co-lead with [Emiliano Gandini](https://github.com/emiliano-go). We promote open-source software, hacker culture, and collaborative technical learning in Uruguay through hands-on workshops, community-driven projects, experimentation, and knowledge sharing.

## Open identity and digital signatures

My work in this area focuses on making the cryptographic capabilities of Uruguay's electronic identity card accessible through open software and public standards.

I contributed native support for the card to [**OpenSC**](https://github.com/OpenSC/OpenSC), implementing a [dedicated card driver and synthetic PKCS#15 layer](https://github.com/OpenSC/OpenSC/pull/3729), followed by [exposure of public identity data as PKCS#15 objects](https://github.com/OpenSC/OpenSC/pull/3747). [Nicolás Gutiérrez](https://github.com/nicolasgutierredev) contributed card identification, testing across different card batches, and subsequent work on contactless access.

[**FirmaUY**](https://firmauy.com/) builds on this open cryptographic infrastructure to provide a set of tools for signing and verifying documents:

- [**FirmaUY Core**](https://github.com/carlosplanchon/firmauy) exposes signing and verification capabilities through a CLI and Python API.
- [**FirmaUY Desktop**](https://github.com/carlosplanchon/firmauy-desktop) provides a graphical application for Windows and Linux, publicly released as an alpha in November 2026.
- [**FirmaUY MCP Inspect**](https://github.com/carlosplanchon/firmauy-mcp-inspect) exposes document signature inspection through the Model Context Protocol.

My related work also includes [signing-attestations](https://github.com/carlosplanchon/signing-attestations).

## Networking and radio mapping

[**Enodia**](https://enodiaproject.org/) explores offline, GNSS-independent localisation using Wi-Fi maps built from walks, turning the urban radio environment into a navigational reference. [Source code](https://github.com/carlosplanchon/enodia).

It builds upon [**ifpeek**](https://github.com/carlosplanchon/ifpeek), an earlier library of mine for native Linux network inspection, whose Wi-Fi scanning capabilities have expanded considerably through Enodia's development.

That work also gave rise to [**asterpipe**](https://github.com/carlosplanchon/asterpipe), which brings an Android phone's GNSS measurements into Linux through Bluetooth PAN and gpsd, providing an independent reference for evaluating positioning accuracy without interfering with Wi-Fi scanning.

Alongside these, [**wifireconnect**](https://github.com/carlosplanchon/wifireconnect) diagnoses connectivity failures and recovers Wi-Fi connections.

## Browser agents

I [contributed lifecycle hooks](https://github.com/browser-use/browser-use/pull/1028) to [**Browser Use**](https://github.com/browser-use/browser-use), adding `on_step_start` and `on_step_end` extension points around each agent step. These hooks let developers instrument, observe, and customize agent execution without modifying the core execution loop, enabling use cases such as tracing, policy enforcement, dynamic control, and integration with external systems. These hooks became part of Browser Use's public API in the 0.x series, and I also authored their [original official documentation](https://github.com/browser-use/browser-use/blob/0346df06f764a7221142234e6f3fc5c4e7ab34f0/docs/customize/hooks.mdx).

## Backend systems

I contribute to [**FastAPI Boilerplate**](https://github.com/benavlabs/FastAPI-boilerplate), a batteries-included foundation for production FastAPI applications, alongside [Igor Benav](https://github.com/igorbenav), whom I had the pleasure of meeting in Rio de Janeiro.

I also maintain [**rsyscall-ng**](https://github.com/carlosplanchon/rsyscall-ng), a modernization of rsyscall that exposes local and remote Linux processes through syscall semantics from Python, with its native side reimplemented in Rust.

## Data ingestion and processing

[**xmlstreamer**](https://github.com/carlosplanchon/xmlstreamer) grew out of my professional work with large-scale data ingestion. It is a Python library designed to process massive and unreliable XML feeds with bounded memory, conservative error recovery, and explicit partial-failure semantics.

## Collaborations

I co-maintain [**ClaudIA**](https://github.com/gauchitodev/ClaudIA), originally created by [@gauchitodev](https://github.com/gauchitodev), an open-source WhatsApp platform combining autonomous AI agents, community management, socioeconomic simulation, and a distributed multi-instance architecture with extensible control planes known as *Colmenas* (hives).

Widely used across our WhatsApp communities, the project took [**SawBot-MD**](https://github.com/martinezanthony/SawBot-MD), developed by [@martinezanthony](https://github.com/martinezanthony), as its technical starting point.

[**ClaudIA-CS1.6**](https://github.com/NicolasBentancur/ClaudIA-CS1.6), by [@NicolasBentancur](https://github.com/NicolasBentancur): a Counter-Strike 1.6 system with AI chat, accounts, economy, jobs, casino, chess, radio and social features.

## Website preservation and reconstruction

My work in website preservation began in 2018, with experiments in copying, preserving, and reconstructing websites.

The [**SpiderCreator**](https://github.com/carlosplanchon/spidercreator) line started in 2019 from the code of [iww](https://github.com/MohamedHmini/iww), created by [Mohamed Hmini](https://github.com/MohamedHmini), and developed from that technical starting point over the following years.

## Market microstructure

[**measurevolume**](https://github.com/carlosplanchon/measurevolume) grew out of a cross-exchange arbitrage system I worked on in early 2020, using order-book snapshots to estimate market-taker pressure from visible depth depletion. The analysis accounts for differences in published book depth through comparable observation windows, price bands, confidence tiers, and equal-window controls.

## Aviation

I've also made a couple of projects related to aviation: a [weight and balance calculator](https://github.com/carlosplanchon/weight-and-balance-calculator-piat) and a [takeoff performance calculator](https://github.com/carlosplanchon/takeoff-performance-calculator-piat) for the airplane I fly, the Pipistrel ALPHA Trainer.

## Arch Linux and terminal environment

My reproducible Arch Linux workstation and terminal environment are defined in [**sway-workstation**](https://github.com/carlosplanchon/sway-workstation), [zsh-classic-stack](https://github.com/carlosplanchon/zsh-classic-stack), and [starship-p10k-rainbow](https://github.com/carlosplanchon/starship-p10k-rainbow).

[**sway-deere**](https://github.com/gauchitodev/sway-deere), developed by [@gauchitodev](https://github.com/gauchitodev), builds upon [sway-workstation](https://github.com/carlosplanchon/sway-workstation) to create a touch-oriented Linux desktop inspired by John Deere's G5 CommandCenter interfaces.

## Other tools

[**outfancy**](https://github.com/carlosplanchon/outfancy) was the first library I built, in 2014, when I was sixteen.

Other projects include [**Python Formal**](https://github.com/carlosplanchon/python-formal), [worldclock-tty](https://github.com/carlosplanchon/worldclock-tty), [plotilleresample](https://github.com/carlosplanchon/plotilleresample), [tokenizesentences](https://github.com/carlosplanchon/tokenizesentences), [deblotch](https://github.com/carlosplanchon/deblotch), [checkcorruptedimages](https://github.com/carlosplanchon/checkcorruptedimages), [sqlitexplorer](https://github.com/carlosplanchon/sqlitexplorer), [llm-pydantic-tools](https://github.com/carlosplanchon/llm-pydantic-tools) and [parse-broken-json](https://github.com/carlosplanchon/parse-broken-json).

## Beyond software

Outside of code, I row and fly, and occasionally contribute [aerial photography](https://commons.wikimedia.org/wiki/Special:ListFiles/Carlosplanchon) of Uruguay to Wikipedia and Wikimedia Commons under public-domain terms (CC0). 🚣🛩️📷

<!--
**carlosplanchon/carlosplanchon** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

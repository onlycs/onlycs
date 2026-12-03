# Hi, I'm Angad

I am a freshman at the University of Maryland. Most of my projects involve robots, physics, random tooling, or shoving Rust into places it doesn't belong. Here are some of my favorites.

## Projects

### [Angad IdP](https://codeberg.org/tendulkar/angad-idp)

An identity provider written in Rust, Go, and Svelte for my homelab, meant to run alongside Authelia. An LDAP outpost is provided (similar to how authentik's works).

### [`transit`](https://codeberg.org/tendulkar/transit)

An transport- and async-framework-agnostic RPC protocol where everything, including protocol schemas, are written entirely in Rust. A `route` fails unless the client and server agree on its entire request-response schema (through type hashing). `uniffi` is used to generate Rust bindings for other languages (Go bindings are used in production for [Angad IdP](https://codeberg.org/tendulkar/angad-idp)).

### [`fluidsim`](https://codeberg.org/tendulkar/fluidsim)

A 2D SPH fluid simulation that I upgraded to 3D for my AP Physics final project. Sebastian Lague's [first fluid simulation video](https://www.youtube.com/watch?v=rSKMYc1CQHE) was a big inspiration. Somehow, I managed to write everything in Rust, including `wgpu` for the host code and `rust-gpu` for the shaders, which compiled to SPIR-V.

I wrote about [making the 2D version](https://angad.page/blog/fluid-simulation/) and [dragging it into the third dimension](https://angad.page/blog/fluid-simulation-in-3-dimensions/).

### [`protein`](https://github.com/Team2791/Protein-2026)

Although not a solo project, my biggest personal accomplishment in the 2026 FRC season was pioneering the use of a Meta Quest 3S to replace PhotonVision entirely, giving us the most accurate localization we've ever had _and_ getting us an Innovation in Controls award, finally completing our [award hexfecta](https://bcr2200.github.io/hexfecta/html_output/2791.html).

Better pose estimates also let me completely redesign our autonomous around a position-based pathfinder rather than the velocity- and time-based trajectory following used by both Choreo and PathPlanner. Although slightly slower (mostly due to a lack of time to tune my algorithm), our routines could recover from bumps, wheel slippage, and temporary jams.

I could never have done this without the help of Dev Bhatia, Naomi Li, or Sidney Xia.

Named after this wonderful old game piece I found at our practice field.
![Protein](https://codeberg.org/tendulkar/.profile/raw/branch/main/protein.jpg)

### [`attendance`](https://codeberg.org/tendulkar/attendance)

An attendance system for FRC teams, because Google Forms and spreadsheets were kind of a pain. It has an end-to-end encrypted student database with WebAssembly on the client, a [generated OpenAPI schema](https://attendance.team2791.org/api/docs), and [the only fully type-safe form library I've ever seen](https://codeberg.org/tendulkar/attendance/src/branch/main/app/utils/form).

You can also just [click a button](https://railway.com/deploy/frc-attendance?referralCode=Y3VMtD&utm_medium=integration&utm_source=template&utm_campaign=generic) to deploy it yourself, which I find to be very cool.

### [`angadOS`](https://codeberg.org/tendulkar/angados)

Truly the epitome of "shoving Rust in places it doesn't belong:" a tiny operating system for RISC-V, written from scratch, in Rust. Although it's temporarily on ice while I work on other stuff, I hope to come back to it and hopefully (re)do a large portion in C.

### [`jasmine`](https://codeberg.org/tendulkar/jasmine)

This started as a janky programming language that transpiled Rust-ish code into Java, mostly because I was taking AP Computer Science and did not enjoy writing boilerplate. Currently, I'm working on hacking `rustc` to see if I can get the combined power of the MIR, HIR, and THIR to get some actual Rust compiling up to Java.

## Regarding AI

For the most part (i.e. with the exception of `gtklock-plugin-parallel-auth`), every project on Codeberg is almost entirely hand-coded with little to no AI usage (except for the research phase). Projects which make heavy use of AI are kept on my GitHub and are prefixed with `vibe-`.

Sometimes, I'll use AI to make minor improvements to long-running services (`angad-idp` as an example).

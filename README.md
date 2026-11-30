<h1 align="center">İbrahim Kalaycı</h1> <p align="center"> Backend & AI Developer · Istanbul, Türkiye </p>
About

I write Rust and Python. Lately that means a Wayland desktop environment, a Linux sandbox for running untrusted code, tooling that lets AI agents drive desktop apps, and a fuzzer for testing LLMs.

I've also done three years of freelance work: web apps, API backends and automation tools for clients, from requirements to deployment.

Featured Projects
Corten Desktop

Wayland desktop environment, compositor and local AI engine, written in Rust.

Compositor on Smithay (DRM/KMS, XWayland, five tiling layouts, direct scanout, VRR)
Shell apps built with Iced (dock, launcher, file manager, settings, lock screen), each running as its own process
In-process local AI: GGUF loading, HNSW vector index, ReAct agent
24 workspace crates
Stack: Rust, Smithay, Iced, D-Bus
rust-sandbox

Rootless Linux sandbox for running untrusted code and AI-agent output.

Calls kernel features directly instead of wrapping Docker, bwrap or libseccomp: namespaces, Landlock, Seccomp-BPF, cgroups v2, OverlayFS
Network egress filtering by domain and CIDR in userspace (smoltcp)
rsb learn traces a command with ptrace and writes a sandbox profile for it
C header and Python bindings
Stack: Rust
AIFuzzer

Open-source gray-box fuzzer for LLMs and AI agents.

Quality-diversity search (MAP-Elites, 54 niches) with bandit-based scheduling and delta debugging for minimal attack inputs
Findings mapped to OWASP LLM Top 10 (2025) and NIST AI RMF
Deterministic canary oracles and embedding-distance scoring; TF-IDF + DBSCAN clustering of results
GitHub Action and Docker support for CI
Stack: Python, Rust, gRPC, SQLite
axdom

Lets AI agents read and control desktop apps through the accessibility tree instead of screenshots.

Turns an app's UI into a compact tree where every element has an ID; agents act on IDs, not pixel coordinates
Backends for Linux (AT-SPI2), Windows (UI Automation) and macOS (AXUIElement)
Runs as an MCP server, a CLI, or a daemon with a hot cache
Password fields are redacted and password managers are blocked by default
Stack: Rust, MCP
AURA-CORE

Local AI assistant: your data never leaves the machine.

Works with any GGUF model through llama.cpp (tested with Qwen 2.5 Coder)
ReAct agent loop with human-in-the-loop approval and guardrails for file, terminal and web tools
In-process vector search written in Rust (HNSW graph + write-ahead log), exposed to Python via PyO3
FastAPI backend and a Tauri 2.0 desktop interface
Stack: Rust, Python, Tauri
CineNyx

Full-stack streaming platform with player, catalog and admin panel.

Multi-audio and subtitle support, resume playback, JWT sessions
Media on AWS S3, served through time-limited presigned URLs; chunked uploads
Automatic metadata import from TMDB
Stack: Angular (TypeScript), Node.js (Express), MongoDB, AWS S3
Tech

Languages
<img src="https://skillicons.dev/icons?i=rust,python,ts,js,cs,php,bash" alt="Rust, Python, TypeScript, JavaScript, C#, PHP, Bash" />

Backend & APIs
<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,dotnet,laravel" alt="Node.js, Express, FastAPI, .NET, Laravel" />

Frontend & Desktop
<img src="https://skillicons.dev/icons?i=angular,react,nextjs,tauri" alt="Angular, React, Next.js, Tauri" />

Databases
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,sqlite" alt="PostgreSQL, MySQL, MongoDB, SQLite" />

DevOps & Tools
<img src="https://skillicons.dev/icons?i=linux,docker,git,githubactions,aws" alt="Linux, Docker, Git, GitHub Actions, AWS" />

Systems & AI
Linux isolation (namespaces, Landlock, Seccomp-BPF, cgroups v2) · Wayland compositors · MCP servers · Local LLM inference (llama.cpp, GGUF) · Vector search (HNSW) · AI agents (ReAct) · LLM security testing (OWASP LLM Top 10)

Currently
Working on Corten Desktop
Preparing for the AWS Certified Machine Learning Engineer – Associate exam
Looking for backend and AI engineering roles
Contact
Email: ibrahimval60@gmail.com
LinkedIn: ibrahim-kalayci
Coderspace: coderspace.io/portfolyo/Shura5860

Open to backend and AI engineering positions: Istanbul (on-site or hybrid), remote, or relocation.

<sub>Corten Desktop is GPL-3.0. rust-sandbox and axdom are MIT or Apache-2.0. AIFuzzer is AGPL-3.0, with a commercial licensing option.</sub>

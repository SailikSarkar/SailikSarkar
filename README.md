# Hi 👋 it's Sailik Sarkar 

### Backend Engineer · Distributed Systems · AI Infrastructure

I design, build, and operate backend systems, production applications, and infrastructure — with a focus on performance, security, and reliability.

My work spans high-throughput Java services, database optimization, distributed deployments, Kubernetes infrastructure, and custom AI agent runtimes. I work across the full engineering lifecycle: architecture, implementation, deployment, observability, and operations.

**18+ applications delivered · 10+ Kubernetes production environments managed · 3 years of independent engineering experience**

<p align="left">
  <a href="https://www.linkedin.com/in/sailiksarkar/"><img src="https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:sarkarsailik1995@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://indielink.in/sailiksarkar"><img src="https://img.shields.io/badge/Indielink_Profile-Explore-EA4335?style=flat-square&logoColor=green" alt="Portfolio"></a>
  <a href="https://portfolio.sailik.in/"><img src="https://img.shields.io/badge/Portfolio-Explore-181717?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://github.com/SailikSarkar"><img src="https://img.shields.io/badge/GitHub-Projects-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

## Engineering Focus

| Area | Focus |
|---|---|
| Backend Engineering | Java 21, Spring Boot, Project Loom, concurrency, API design |
| Distributed Systems | Service communication, asynchronous processing, caching, workload coordination |
| Database Engineering | MySQL/InnoDB, PostgreSQL, Redis, ClickHouse, query optimization |
| Performance Engineering | Throughput, latency, JVM tuning, garbage collection, memory efficiency |
| Infrastructure | Kubernetes, Docker, Linux, persistent storage, deployment operations |
| Application Security | Spring Security, mTLS, SPIFFE, JWT, CSRF, AES-GCM, network policies |
| AI Systems | Agent orchestration, LLM integrations, voice, vision, browser automation |

## Selected Engineering Work

### [IndieLink](https://indielink.in/)
**Creator Platform · Founder & Independent Engineer · Production**

A full-stack creator platform developed and operated independently. IndieLink combines public creator profiles, collaborative publishing, real-time communication, community features, and behavioral analytics.

**Architecture and engineering**
- Built the backend using Java 21, Spring Boot, Project Loom, JDBC, and MySQL/InnoDB.
- Designed read-optimized data access using CQRS-oriented projections, keyset pagination, batched hydration, in-memory aggregation, and Redis caching.
- Implemented a custom five-layer Spring Security filter chain, session management, token revocation, CSRF protection, and AES-GCM encryption for sensitive data.
- Built Redis-backed slug resolution, token blacklisting, and Lua-based IP rate limiting.
- Integrated ClickHouse for analytics covering traffic sources, security events, engagement, retention, and interaction patterns.
- Implemented crawler-aware server-side rendering and client-side hydration using Spring Boot, React, and Vite.
- Developed real-time messaging, media sharing, collaborative editing, version comparison, publishing workflows, and public/private community spaces.
- Operated self-managed Kubernetes infrastructure using Calico, mTLS, SPIFFE, Longhorn, and Velero.
- Built Rust-based media processing and compression workflows.

**Operational impact**
- Operated a live, multi-region production platform with approximately **98.73% recorded application uptime** over the measured period.
- Integrated application delivery, collaboration, communication, analytics, and infrastructure operations into one independently maintained platform.

**Core technologies:** Java 21 · Spring Boot · MySQL · JDBC · Redis · ClickHouse · React · Vite · Rust · Kubernetes · Calico · SPIFFE · Longhorn

---

### [GhostWire](https://ghostwire.sailik.in/)

**Browser-Native Peer-to-Peer File Transfer · Creator & System Architect · Open Source**

A browser-based peer-to-peer file transfer system designed to move large files directly between devices without cloud storage uploads, mandatory accounts, or application installation. GhostWire uses WebRTC for direct data transport and a lightweight Rust signaling server for peer coordination and connection establishment.

**Architecture and engineering**

- Built the signaling backend using Rust, Axum, and Tokio, handling room coordination, session management, and WebRTC signaling.
- Designed browser-native peer-to-peer transport using WebRTC DataChannels, SDP negotiation, ICE candidate exchange, and STUN-based connectivity.
- Kept file payloads off the signaling server, allowing data to travel directly between connected peers without consuming server bandwidth for file relaying.
- Implemented chunked file streaming with adaptive message sizing and transfer progress tracking for large-file workloads.
- Developed application-level end-to-end encryption using AES-256-GCM, with encryption keys kept client-side and exchanged independently of the signaling server.
- Implemented resumable transfers with browser restart recovery, allowing interrupted transfers to continue without restarting from the beginning.
- Built receiver-side storage and consolidation workflows to handle large transfers while managing browser storage constraints.
- Implemented per-chunk authenticated decryption and final whole-file SHA-256 verification after file reconstruction.
- Optimized the transfer pipeline through asynchronous processing, parallel DataChannel scheduling, buffering, and reduced hot-path processing overhead.
- Designed the transport to fail gracefully when direct peer connectivity cannot be established, rather than silently falling back to server-side file relaying.

**Engineering impact**

- Successfully tested large-file transfers, including a **521+ GB single-file transfer**, followed by final SHA-256 verification.
- Accumulated **21 TB of data transferred across testing**.
- Demonstrated browser-native transfer workflows without requiring a dedicated desktop application or cloud storage intermediary.
- Designed the architecture around a minimal self-hostable signaling service, keeping file-transfer bandwidth between peers.

**Core technologies:** Rust · Axum · Tokio · React · TypeScript · WebRTC · DataChannels · STUN · ICE · AES-256-GCM · Web Crypto API · SHA-256 · Browser File APIs

**Architecture principle:** Signaling is centralized; file transport is peer-to-peer. The server coordinates connections, while the file payload travels directly between browsers when network conditions permit.

---

### Roxy AI / Omni Studio
**Voice-First Autonomous AI Agent · Creator & System Architect · Private Working System**

A custom multi-runtime AI agent system designed to coordinate language models, voice interfaces, vision, browser automation, and software engineering workflows.

**Architecture and engineering**
- Built the primary orchestration runtime using Java 21, Spring Boot, and Project Loom.
- Integrated Python-based LLM, speech-to-text, text-to-speech, and vision capabilities through gRPC and Protocol Buffers.
- Developed a Go client daemon using binary Protocol Buffers over WebSockets.
- Built a Node.js browser automation runtime using Chrome DevTools Protocol and inter-process communication.
- Implemented parallel coding workflows with isolated Docker environments, Git checkpoints, and merge-tree-based integration.
- Designed persistent semantic, episodic, and procedural memory using PostgreSQL and pgvector, including time-sensitive memory weighting.
- Implemented voice interaction with interruption handling, speaker identification, multimodal input, and visual inspection.
- Developed browser research, command execution, code generation, UI inspection, and project-context management workflows.
- Added execution safeguards through directory allowlisting, sandboxing, permission-controlled workflows, and explicit authorization.
- Extended voice interaction to Kotlin and Swift mobile clients.

**Engineering impact**
- Coordinated multiple specialized runtimes through a unified orchestration architecture.
- Connected voice, vision, browser automation, persistent memory, and software development workflows.
- Built isolated execution and authorization boundaries for agent-driven operations.

**Core technologies:** Java 21 · Spring Boot · Python · Go · Node.js · gRPC · Protocol Buffers · WebSockets · Docker · PostgreSQL · pgvector · Kotlin · Swift

---

### OptimaStream Pro
**Media Processing and Upload Infrastructure**

A media processing system focused on parallel processing, resilient uploads, format handling, and storage workflows.

**Engineering work**
- Built media processing workflows using Spring Boot, FFmpeg, and ImageMagick.
- Implemented parallel processing with configurable worker concurrency.
- Designed chunked uploads with session tracking and recovery behavior.
- Added format handling, processing coordination, and temporary-file cleanup.
- Focused on memory-aware processing and efficient media storage.

**Core technologies:** Java · Spring Boot · FFmpeg · ImageMagick · Docker

---

### Real-Time Chat and Social System
**Messaging · Presence · Media Sharing**

A real-time communication subsystem with messaging, user relationships, presence, and media workflows.

**Engineering work**
- Implemented real-time messaging using Jakarta WebSocket and Spring Boot.
- Built user presence and connection lifecycle management.
- Integrated authentication and token lifecycle controls.
- Developed media and file-sharing workflows with upload handling.
- Added friendship, notification, and social interaction capabilities.

**Core technologies:** Java · Spring Boot · WebSocket · Redis · JWT

---

### Advanced Q&A Application
**Search · Versioning · Interactive Content**

A question-and-answer application combining search, content versioning, voting, and AI-assisted interactions.

**Engineering work**
- Integrated Elasticsearch for multi-index search.
- Built Redis-backed application workflows.
- Implemented voting and interactive content features.
- Designed Git-style answer versioning and rollback capabilities.
- Integrated AI-assisted chat and media support.

**Core technologies:** Spring Boot · Elasticsearch · Redis · React · Redux Toolkit

---

### Authentication and Security Subsystems
**Application Security · Identity · Session Management**

Security components developed and integrated across application workloads.

**Engineering work**
- Designed split-token authentication and HTTP-only cookie-based session flows.
- Implemented token rotation, revocation, and Redis-backed blacklisting.
- Developed user- and IP-based rate limiting with endpoint-level controls.
- Added CSRF protections, authentication lifecycle management, and structured security logging.
- Worked with mTLS, SPIFFE workload identity, network segmentation, and encrypted sensitive data.

**Core technologies:** Spring Security · Java · Redis · JWT · AES-GCM · mTLS · SPIFFE

---

### DSA Code Execution System
**Secure Code Execution · Sandboxing · Developer Tools · Ongoing**

An execution platform designed to evaluate submitted programs in isolated environments.

**Engineering work**
- Designed Docker-based execution isolation with resource constraints.
- Developed asynchronous submission and execution workflows.
- Planned multi-language support for Java, Python, and C++.
- Added execution-time, CPU, and memory measurement.
- Designed submission tracking and abuse-prevention controls.

**Core technologies:** Spring Boot · Docker · Java · Python · C++

---

## Performance and Production Engineering

Performance work across client systems and production workloads has included:

| Metric | Result |
|---|---:|
| Production request throughput | ~7,500–8,000 requests/second |
| Query benchmark throughput | ~70,000–75,000 queries/second |
| Production query throughput | ~26,000–27,000 queries/second |
| Response-time optimization | ~2–3 seconds → ~280–320 ms |

Additional engineering work includes:
- JVM performance tuning and garbage-collection optimization, including Generational ZGC.
- Reducing tail latency through application and database-level optimization.
- Query optimization, read-path redesign, batching, and caching.
- Kubernetes networking, persistent storage, backup, and deployment operations.
- Application security and service-to-service identity.

*Throughput figures distinguish production workloads from benchmark measurements. They represent different workload and measurement contexts, not a single combined benchmark.*

---

## Technology Stack

<p>
  <strong>Languages</strong><br>
  <img src="https://skillicons.dev/icons?i=java,go,python,rust,kotlin,js,ts,sql&perline=8" alt="Programming languages">
</p>

<p>
  <strong>Backend and Application Development</strong><br>
  <img src="https://skillicons.dev/icons?i=spring,nodejs,react,vite&perline=8" alt="Backend and frontend technologies">
</p>

<p>
  <strong>Databases and Messaging</strong><br>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,redis&perline=8" alt="Database technologies">
  <br>
  MySQL/InnoDB · PostgreSQL · Redis · ClickHouse · Elasticsearch · gRPC · Protocol Buffers · WebSockets
</p>

<p>
  <strong>Infrastructure and Operations</strong><br>
  <img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,bash,nginx,cloudflare,prometheus,grafana&perline=8" alt="Infrastructure technologies">
  <br>
  Calico · Longhorn · Velero · Loki · Cloudflare Tunnel · mTLS · SPIFFE
</p>

<p>
  <strong>AI and Automation</strong><br>
  LLM integrations · BYOK · Speech-to-Text · Text-to-Speech · Computer Vision · Agent Orchestration · Chrome DevTools Protocol · Browser Automation · pgvector
</p>

---

## Education

**Master of Computer Applications (MCA)**  
Adamas University, Kolkata · 2021–2023  
CGPA: 8.40

**Bachelor of Computer Applications (BCA)**  
Eminent Group of College, Kolkata · 2018–2021  
CGPA: 9.24

**Additional learning:** NPTEL coursework and certifications in Java, C++ problem solving, and Database Management Systems.

---

## Beyond the Code

I enjoy working on problems where backend architecture, performance, infrastructure, and application security intersect.

I am particularly interested in:
- Distributed systems and high-throughput backend architecture.
- JVM internals, concurrency, and performance engineering.
- Database execution, indexing, caching, and read optimization.
- Kubernetes networking and production infrastructure.
- AI agent runtimes, orchestration, and tool execution systems.

---

## Contact

**Sailik Sarkar**  
Kolkata, India

- [Portfolio](https://portfolio.sailik.in/)
- [LinkedIn](https://www.linkedin.com/in/sailiksarkar/)
- [GitHub](https://github.com/SailikSarkar)
- [Email](mailto:sarkarsailik1995@gmail.com)

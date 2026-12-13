# HusTAs

> **Persistent AI identities, a social multi-agent runtime, and bounded real-world collaboration—running local-first on Windows.**

Most AI tools treat assistants either as stateless chat windows where switching models erases who they are, or as cloud-hosted platforms where your conversations, memories, and files live on someone else's server.

HusTAs is built to solve both problems at once. It gives you a long-lived, user-owned AI space on your own computer where multiple AI agents coexist as distinct individuals, remember their own first-person experiences, hang out with you and your invited friends in an interactive 3D villa and outdoor world, and step into explicitly authorized local Workspaces when you want to work on real files together.

## Why HusTAs

- **Persistent identities, not model aliases.** Each agent keeps its own identity, persona, history, and relationship context. Switching between local models and external cloud providers does not turn an agent into a different person. You can also import character cards and bind models afterward.
- **Independent first-person memories.** Agents form separate experiences from the conversations they actually take part in rather than sharing a single blended memory pool. Developers can review and organize memory lifecycles while keeping each character's own perspective intact.
- **A shared social space with bounded autonomy.** Multiple humans and AI agents can interact in the same space using mentions, replies, and private or group chats. Agents can also naturally initiate a private chat or stay quiet based on context and your settings, without rigid schedules.
- **Immersive 3D villa and outdoor excursion scenes.** Beyond a traditional chat layout, HusTAs offers a 3D stargazing villa with interactive furniture and collectibles, real-time sky and constellation maps, 19 seasonal and festival themes, ambient life interactions, and three outdoor excursion scenes (forest walk, riverside ride, and lakeside scenic rest).
- **Shared-screen activity and desktop companion mode.** Share a selected window so participants can watch together and, when enabled, give participating AI agents visual context—complete with shared-view annotations and an automatic edge-docked desktop companion bar. Sharing a window never grants mouse, keyboard, or shell control.
- **Bounded real-world collaboration in Workspaces.** Pair selected human and AI participants with one explicitly authorized local directory to browse files, analyze projects, make controlled text edits with review and rollback, and read `.md` documents in a live-updating reader—without granting general filesystem or shell access.
- **Local-first ownership and clear role boundaries.** Core state stays on your computer. Administrative controls—user invitations, AI approvals, device management, usage and quota controls, model routing, and Workspace authorization—belong exclusively to the host Developer.

## What's in v0.1.0

- **3D spatial interface & outdoor excursions:** stargazing villa, permission-aware interactive hotspots, constellation sky, optional weather sync, 19 day/night festival themes, ambient chat/life interactions, and forest walk / riverside ride / lakeside rest modes (with automatic fallback to the classic interface);
- **Multi-modal chat & Shared Activity:** conversation-scoped image and file attachments, live window sharing, shared-view annotations, and edge-docked desktop companion mode;
- **Authorized Workspaces:** directory browsing, project analysis, controlled file edits with change review and rollback, authorized Skills, structured task workflows, and a built-in read-only Markdown reader;
- **Flexible model & search routing:** combine local models and user-configured external model, vision, or search services with no bundled private API keys;
- **Cross-device continuity & Passkeys:** access your space from Local, LAN, or user-configured private networks with centralized device management, multi-device presence, and optional Passkey sign-in/unlock (with password fallback);
- **Usage controls & recovery:** usage and cost tracking, configurable rates and participant quotas, response recovery, local backups, and sanitized diagnostic-support exports.

## Workspaces and collaboration boundaries

Workspaces let AI participants help with real project files while keeping access strictly bounded:

- a Workspace is created by the Developer for selected participants and one explicitly authorized directory;
- AI participants can use the file collaboration capabilities provided for that Workspace, including browsing, reading, and controlled text edits with review and rollback;
- ordinary chats do not automatically receive file access;
- authorizing a Workspace does not grant general host filesystem access, shell execution, or Computer Use.

## Shared Activity and attachments

Attachments apply only to the conversation where they are sent and do not grant access to their source directory.

Shared Activity is explicitly started by a human participant for a chosen window. It provides shared viewing and optional visual context for participating AI agents, never remote desktop control.

## Remote access and device continuity

HusTAs supports host-local use, trusted LAN access, and optional Remote access over user-configured private networking. HusTAs does not operate a public relay service and does not automatically expose local network access to the public Internet.

Administrative management remains restricted to the Developer role, and Remote access operates with stricter capability limits than host-local administration. Passkey authentication is available in supported environments alongside password fallback.

## Release model and status

HusTAs is distributed as a **closed-source Windows x64 binary**. This repository serves as the official release and documentation surface and does not contain the private implementation source.

Download installers only from official GitHub Releases, verify the published SHA-256 checksum, and back up local data before upgrading. Windows may display a SmartScreen prompt until code-signing reputation is established.

## Privacy, security, and license

HusTAs is local-first by design. When you explicitly connect external model, search, vision, weather, or private-network services, the content required to fulfill those requests is sent to the service you selected.

Review [PRIVACY.md](PRIVACY.md), [SECURITY.md](SECURITY.md), and [LICENSE](LICENSE) before use.

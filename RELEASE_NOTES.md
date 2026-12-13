# HusTAs v0.1.0

First official Windows x64 release of the HusTAs 0.1 series.

HusTAs v0.1.0 unites **persistent AI identities**, a **social multi-agent runtime**, and **bounded real-world collaboration** in a local-first Windows desktop application—combining an interactive 3D villa and outdoor excursion scenes, multi-modal attachments, desktop companion screen-sharing, authorized Workspace collaboration with change rollback, and cross-device access with Passkeys.

## Highlights

### 3D spatial room and outdoor excursion scenes

Alongside the classic interface fallback, v0.1.0 introduces a spatial 3D environment:

- **Stargazing villa:** permission-aware interactive hotspots, architectural walnut furniture and collectibles, and mobile single-finger look-around;
- **Dynamic sky, weather, and 19 festival themes:** day/night lighting, constellation star map, optional real-world weather sync, and seasonal/festival atmosphere;
- **Outdoor excursion modes:** forest walk, riverside ride, and lakeside scenic rest scenes with synchronized time and weather;
- **Ambient life & chat interactions:** distinct chat-bubble colors, playful bubble and avatar interactions, seasonal/weather input effects, coffee brewing, incense lighting, and tactile furniture interactions.

### Multi-modal attachments, Shared Activity, and desktop companion mode

Send images and file attachments within conversation scope without granting access to the file's source directory.

When sharing a selected window in Shared Activity, participants can watch together, use lightweight shared-view annotations in ordinary chats, and switch automatically into an edge-docked desktop companion bar. Shared Activity provides visual context only and never grants mouse, keyboard, shell, or Computer Use control.

### Authorized Workspaces and structured collaboration

Developers can pair selected human and AI participants with an explicitly authorized local directory:

- browse project files, run bounded analysis, and perform controlled text-file edits;
- use authorized Skills and structured task confirmation/review workflows for ongoing work;
- review and roll back controlled file changes;
- view `.md` files in a built-in read-only Markdown reader that stays in sync with external edits.

Workspace file access remains restricted to the authorized directory and never grants general host filesystem access, shell execution, or Computer Use.

### Model, vision, and search routing

Combine local models with user-configured external language, vision, or search providers. No private API keys are bundled with the installer; external requests and billing follow the services you choose to configure.

### Cross-device continuity, device management, and Passkeys

Use HusTAs locally, across a trusted LAN, or over user-configured private networking for Remote access. Developers can manage and revoke authorized devices from a centralized view, and supported environments offer Passkey sign-in and unlock with password fallback. Remote access operates under stricter capability limits than host-local administration.

### Usage controls, backups, and diagnostics

Track usage and costs with configurable rates and participant quotas, create and restore local backups, recover interrupted responses, and export sanitized diagnostic bundles for troubleshooting.

## Before installing

- Back up important local data before installing or upgrading.
- Use Windows x64 and download binaries only from the official HusTAs GitHub Release page.
- Verify the published `HusTAs-Setup-x64.exe.sha256` checksum.
- Windows may warn about an unsigned installer until code signing and publisher reputation are established.
- Review `PRIVACY.md` and `SECURITY.md` before enabling external services, Workspaces, Shared Activity, or Remote access.
- No private API key, personal database, or local model weight is bundled with the installer.

# HusTAs v0.1.0-preview.3

Third HusTAs Windows x64 preview / beta iteration.

Preview 3 extends the existing persistent multi-agent chat and bounded Workspace baseline with a spatial interface, attachments, expanded authorized Workspace collaboration, optional search routes, stronger recovery/diagnostics, and an optional private-network Remote path.

## What's new

### Optional 3D room interface

Preview 3 includes an optional 3D room interaction surface. The traditional interface remains available as a fallback so core chat, settings, and collaboration are not intended to depend on advanced rendering support.

### Attachments and visual context

Chat attachments can be sent within conversation scope. Image and other visual handling depends on the configured model/provider capability and the Developer's routing choices.

Attachment access does not grant access to the file's original directory. Shared-screen activity remains explicitly user-initiated and does not grant remote input or general Computer Use authority.

### Expanded Workspaces

Developers can create Workspaces with selected human and AI participants and an explicitly authorized local directory.

Preview 3 expands Workspace capabilities to include scanning, file-tree navigation, bounded analysis, and text-file collaboration inside the authorized root. Workspace access remains intentionally bounded:

- ordinary chats do not inherit Workspace filesystem authority;
- invited ordinary members do not inherit the Developer's host-file authorization merely by joining a Workspace conversation;
- paths outside the authorized root are rejected;
- common credential-bearing paths are excluded from Workspace file access;
- Workspace access does not add shell access, unrestricted filesystem access, or general Computer Use.

### Search routing

The Developer can configure supported search paths and provider capabilities. No search-provider key is bundled with HusTAs. External search can involve third-party network use and charges according to the service selected and configured by the user.

### Optional Remote path

Preview 3 adds an optional Remote path intended for user-configured private-network connectivity. The same account identity is preserved, but Remote access applies stricter server-side capability limits than Local/LAN Developer access.

HusTAs does not automatically expose the ordinary LAN listener to the public Internet and does not require a HusTAs-operated public relay service for the normal release path.

### Permissions and usage controls

Developer-only management remains separated from ordinary-user participation. Preview 3 adds further resource, concurrency, and provider-scoped usage controls intended to keep ordinary-user activity bounded without turning public group participation into a separate administrative role.

### Recovery and diagnostics

Preview 3 improves interrupted-generation recovery, tool-loop finalization, runtime diagnostics, and diagnostic-support export.

Diagnostic material can contain sensitive information. The product can produce a sanitized support-oriented copy, but sanitization cannot guarantee removal of every item of personal information. Review any diagnostic material before sharing it.

### Compatibility and continuity

Preview 3 continues compatibility work around model/provider configuration, conversation continuity, mentions/replies, mobile presentation, and multi-agent context. Preview software may still change behavior and data formats between releases.

## Before installing

- Treat this as preview / beta software and back up important local data.
- Use Windows x64 and download binaries only from the official HusTAs release surface.
- Verify the checksum published with the installer.
- Windows may warn about an unsigned or low-reputation preview build until code signing and publisher reputation are established.
- Review `PRIVACY.md` before enabling external model, search, vision, Workspace-file, Remote, or shared-screen features.
- Review `SECURITY.md` before granting local-directory access or enabling LAN/Remote connectivity.
- No private API key, personal HusTAs database, model weight, or local model installation is bundled with the installer.

The public repository does not include the private HusTAs implementation source.

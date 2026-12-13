# Privacy

HusTAs follows a **local-first** model: the host user controls the application instance and its local state.

## Local operation

Core conversations, agent profiles, relationships, memories, Workspace settings, usage records, and runtime data are stored on the host computer rather than in a HusTAs-operated central cloud service.

Protect that local data as you would other private application data.

## External services

HusTAs can optionally connect to services that you explicitly select and configure, such as external language models, vision models, search providers, weather services, or private-network tools.

When an external service is enabled, the content required to fulfill that specific request—such as relevant conversation content, Workspace file content used for a task, search queries, or shared-screen/attachment visuals—may be sent to the provider you selected. The third party's own terms, privacy practices, retention policies, and billing rules then apply.

Using local models keeps more processing on the host computer, while using external providers sends request content to those services. No private API key is bundled with the installer.

## Workspaces and local files

A Workspace is associated with a local directory explicitly chosen by the Developer.

Workspace file access is restricted to that authorized Workspace. Ordinary chats do not automatically receive file access, and invited ordinary users do not inherit host-directory administration rights.

If an external model is used inside a Workspace, file content read for that task may be included in requests sent to that model provider. Only authorize directories whose contents you are comfortable using with the configured participants and models.

## Attachments and Shared Activity

Attachments apply only to the conversation where they are sent and do not grant access to their source directory.

Shared Activity is started explicitly by a human user for a selected window. Screen visuals may be viewed by conversation participants and, when configured, supplied as visual context to participating AI models. Shared Activity never provides remote mouse, keyboard, or shell control.

## Human participants and network access

If other people are invited into a host-controlled HusTAs instance, their messages and shared activity in that space are stored on the host instance. Workspace participants may see AI responses that summarize or quote files from that Workspace.

Optional Remote access is intended to run over a user-configured private network. HusTAs does not operate that network or receive your network provider's account credentials.

## Diagnostics and backups

Logs, backups, databases, screenshots, or diagnostic exports may contain sensitive conversation or configuration data.

Diagnostic-support export can generate a sanitized copy to help reduce sensitive content, but sanitization cannot guarantee removal of every piece of personal information. Always review diagnostic material before sharing it.

## Optional 3D scene location and weather

In the optional 3D room and outdoor excursion scenes, birthday and location preferences are stored locally per account/browser and are never inferred from IP addresses. Real-world weather is off by default; only when you explicitly set a location and enable weather updates does the client send coarse location coordinates (rather than precise GPS or IP lookup) to the weather service.

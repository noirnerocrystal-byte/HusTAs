# Security

HusTAs is a local-first desktop application that may optionally connect to user-selected external AI, search, vision, and private-network services.

## Safe use

- Use releases obtained from the project's official distribution surface and verify the published checksum.
- Do not expose the normal HusTAs LAN listener directly to the public Internet. Treat LAN/Remote access as access to a private application, not as a hardened public web service.
- Treat local application data, credentials, logs, backups, Workspace metadata, and diagnostic bundles as sensitive. Do not post them publicly.
- External providers have their own security, privacy, account, and billing policies. Only connect services you intend to use.
- A compromised Windows account or host machine can compromise locally stored application data; HusTAs is not intended to provide a second security boundary against a fully compromised host.

## Workspace isolation

Workspace file access is scoped to the local directory explicitly selected by the Developer.

Security expectations include:

- ordinary chats do not receive Workspace filesystem access;
- joining a Workspace conversation does not automatically grant an ordinary User the Developer's host-file authorization;
- common credential-bearing paths are excluded from Workspace file access;
- access outside the selected root is rejected;
- deleting a Workspace does not delete the host's actual files;
- Workspace access does not imply shell access, unrestricted host filesystem access, or general Computer Use.

A Workspace should be treated as permission to use the selected directory for that Workspace only, not as general permission to inspect the host filesystem.

Workspace isolation is an application-level access-control boundary. It is not an operating-system security sandbox and is not intended to protect data from a process or user account that already has broader access to the host system.

## Application roles

Administrative functions are restricted to the Developer role.

Developer-only capabilities include management of groups, Workspace authorization, and other instance-level configuration. Ordinary users can participate in conversations and Workspaces they have been invited to, subject to their actual permissions.

Server-side authorization remains the enforcement boundary; hiding a control in the UI is not treated as sufficient authorization by itself.

## LAN and Remote access

HusTAs distinguishes host-local, trusted-LAN, and optional Remote access. Account identity and access path are separate facts: using the same account through Remote does not automatically grant the full capability set available to the host-local Developer.

Remote access is intended to operate over user-configured private connectivity. HusTAs does not automatically expose the ordinary LAN listener to the public Internet and does not require a HusTAs-operated public relay service for the normal release path.

Network configuration outside HusTAs remains the user's responsibility. Use appropriate private-network policy and host/firewall controls for the environment in which HusTAs runs.

## Shared-screen activity

Shared-screen activity is view/context sharing, not Computer Use.

HusTAs does not grant AI participants mouse control, keyboard control, remote desktop control, shell access, or automatic interaction with the user's computer through Shared Activity.

## External model and search connections

Model, search, and provider connections are validated when used. Restored or imported identifiers do not mean that an external connection is already authenticated or verified.

No provider/search API key is embedded in the public installer.

## Diagnostics

Diagnostic material can contain sensitive information. A diagnostic-support export is intended to reduce sensitive content, but sanitization cannot guarantee removal of every item of personal information. Review diagnostic material before sharing it.

## Reporting a security issue

Do not publish credentials, private user data, local-file contents, or actionable exploit details in a public issue.

If no private reporting channel is listed for the current release, open only a minimal public issue stating that you need a private security contact, without including exploit details.

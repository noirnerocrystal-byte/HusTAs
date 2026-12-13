# Security

HusTAs is a local-first desktop application that can optionally connect to user-selected external AI, search, vision, weather, and private-network services.

## Safe use

- Download releases only from the official HusTAs distribution surface and verify the published SHA-256 checksum.
- Do not expose local network access directly to the public Internet. Treat LAN and Remote access as access to a private application, not a public web service.
- Treat local application data, credentials, backups, and diagnostic bundles as sensitive and do not post them publicly.
- Only connect external services and API keys that you intend to use.
- HusTAs relies on the security of the underlying Windows host and user account; it cannot protect local data if the host operating system or user account is already compromised.

## Workspace boundaries

Workspace file collaboration is scoped to the local directory explicitly authorized by the Developer:

- AI participants can only use the file collaboration capabilities granted to that authorized Workspace;
- ordinary chats do not automatically receive Workspace file access;
- invited ordinary users can collaborate within Workspaces they are invited to, without receiving Developer directory-authorization rights;
- file changes made through Workspace collaboration support review and rollback;
- deleting a Workspace in HusTAs does not delete the underlying files on disk;
- Workspace access does not grant shell execution, unrestricted host filesystem access, or general Computer Use.

Only authorize project directories that you intend to use for collaboration, and avoid authorizing directories that store sensitive credentials or private keys.

Workspace isolation is an application-level access-control boundary, not an operating-system security sandbox.

## Roles and access paths

Administrative capabilities—including group management, user invitations, device revocation, quota configuration, and Workspace authorization—are restricted to the Developer role.

HusTAs distinguishes host-local administration, trusted-LAN access, and optional Remote access over user-configured private connectivity. Using an account over Remote access applies stricter capability limits than host-local Developer access.

Passkey sign-in and unlock are available in supported platform/browser environments with password fallback; Passkey synchronization does not by itself grant cross-device trust or elevate role permissions.

Network and firewall configuration outside HusTAs remains the host user's responsibility.

## Shared Activity and external connections

Shared Activity provides view and visual-context sharing only; it never grants AI participants mouse control, keyboard control, remote desktop control, or shell access.

No external provider or search API key is bundled with the installer. Configured model and search connections are validated when used.

## Diagnostics and reporting

Sanitized diagnostic exports are intended to reduce sensitive content for troubleshooting, but cannot guarantee removal of all personal information. Review any diagnostic bundle before sharing it.

Do not post credentials, private data, or actionable exploit details in a public issue. If you need to report a security issue, open a minimal issue requesting a private contact channel without disclosing exploit details.

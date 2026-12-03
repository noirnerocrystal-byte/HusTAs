# Privacy

HusTAs follows a **local-first** model: the host user controls the application instance and its local state.

## Local operation

Core conversations, agent configuration, relationships, memories, Workspace configuration, usage/accounting state, and other runtime data are designed to be stored on the host computer rather than in a HusTAs-operated central service.

Protect that local data as you would other private application data.

## External services

HusTAs can optionally use services selected and configured by the user, such as external language models, search providers, vision-capable models, or private-network products.

When such a feature is enabled, the content required to perform that request may be sent to the selected third-party service. Depending on the feature and model configuration, that content may include:

- conversation messages and relevant conversation context;
- agent or memory context required for a response;
- Workspace file-tree metadata;
- content from a Workspace file read for the current task;
- search queries and search-related request content;
- shared-screen or attachment visual context when an AI participant is given that input.

The third party's own terms, privacy practices, retention policies, account settings, and billing rules then apply.

Using a fully local model path can keep more processing on the host. Using an external provider necessarily changes that boundary. HusTAs should therefore not be interpreted as claiming that data "never leaves the device" under every configuration.

No private API key is bundled with the public installer. External-provider credentials are supplied by the user through their own configuration or environment.

## Workspaces and local files

A Workspace can be associated with one local directory explicitly selected by the Developer.

Workspace file access is intended to remain scoped to that authorized root. Ordinary chats do not receive Workspace filesystem access merely because Workspace functionality exists elsewhere in the application, and invited ordinary members do not automatically inherit the Developer's local-file authorization.

Common credential-bearing paths are excluded from Workspace file access. If an externally hosted model is used inside a Workspace, Workspace metadata and file content read for that task may be sent to the selected model provider.

Grant Workspace access only to directories whose contents you are comfortable using with the configured models and participants.

## Attachments

Attachments are scoped to the conversation in which they are sent. Sending a file does not grant access to its original directory.

If an external model or vision service is used to process an attachment, the content required for that request may be sent to that selected provider.

## Shared-screen activity

Shared-screen activity is initiated explicitly by a human user.

Screen content may be visible to human participants in the conversation and, when configured, may be provided as visual context to participating AI models.

Shared-screen activity does not by itself provide Computer Use, remote mouse control, remote keyboard control, or shell access.

## Human participants

If other people are invited into a HusTAs instance, their messages and activity become part of the host-controlled instance. The host user is responsible for using and sharing that data appropriately.

Workspace participants may see conversation content and Shared Activity available to that conversation. They may also see AI responses that quote, summarize, or otherwise use content read from files inside the Workspace's authorized directory. Workspace management and filesystem authorization remain restricted to the Developer role.

## LAN and Remote access

LAN and optional Remote use add network-access surfaces to the host-controlled instance.

Remote is intended to operate over a user-selected private-network product or equivalent private connectivity. HusTAs does not operate that private network and does not receive the network provider's account credentials. The selected provider may observe its own connection or control-plane metadata according to its policies.

HusTAs may retain source/device/session provenance needed for authentication, permission enforcement, recovery, and auditing. This provenance does not turn a Remote device into a separate human identity.

## Diagnostics and backups

Logs, backups, exported data, screenshots, databases, or diagnostic bundles may contain sensitive information, including conversation text, local paths, Workspace metadata, model configuration, provider information, or error details.

An explicit diagnostic-support export can create a sanitized support-oriented copy rather than modifying the live database. Sanitization is intended to reduce sensitive content but cannot guarantee removal of every item of personal information, especially when model-assisted de-identification is used.

Review diagnostic material before sharing it and do not publish credentials, private conversation data, or sensitive local-file contents.

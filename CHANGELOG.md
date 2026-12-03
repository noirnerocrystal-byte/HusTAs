# Changelog

## v0.1.0-preview.3

Third Windows x64 preview / beta iteration.

Highlights:
- added an optional 3D room interface while retaining the traditional interface fallback;
- added chat attachments and expanded visual-context handling;
- expanded Developer-authorized Workspace scanning, analysis, and bounded text-file collaboration;
- added optional search routing configured by the Developer;
- added an optional private-network Remote path with stricter Remote capability limits than Local/LAN Developer access;
- strengthened Local/LAN/Remote provenance and permission separation;
- strengthened Workspace credential-file filtering and cross-capability data boundaries;
- added bounded diagnostic-support export and stronger runtime recovery/diagnostic handling;
- improved interrupted-generation recovery, tool-loop finalization, and model-output diagnostics;
- added provider-scoped ordinary-user budgets and further resource/usage controls;
- continued mobile, conversation-continuity, multi-agent context, and Workspace reliability improvements.

## v0.1.0-preview.2

Second Windows preview / beta iteration.

Highlights:
- added Developer-managed workspaces built on the existing group-chat implementation;
- added per-workspace restricted local-directory access;
- added workspace file-tree context with on-demand file reading inside the authorized root;
- retained mentions, replies, participant handling, and shared-screen activity inside workspace group conversations;
- strengthened Developer / ordinary-user permission separation;
- ordinary users can participate in groups they are invited to but cannot create, delete, or manage groups or workspaces;
- workspace group usage is included in token accounting and reported separately from ordinary group-chat usage;
- improved compatibility for imported personas whose model provider has not yet been configured;
- fixed conversation-access compatibility for existing data;
- improved mention display so internal IDs are resolved to current display names;
- improved mobile alignment for the current user's own messages;
- continued security hardening around workspace path isolation and cross-workspace access.

## v0.1.0-preview.1

Initial public Windows preview.

Highlights:
- persistent multi-agent social runtime;
- agent identity independent of a single model binding;
- shared desktop activity support;
- local-first operation with optional user-selected external model services;
- closed-source Windows x64 binary distribution.

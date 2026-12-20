# Lightroom MCP

`server/` contains the TypeScript MCP server. `plugin/LightroomMCP.lrplugin/`
contains the Lua plugin. Keep TypeScript strict and use `.js` suffixes on ESM
imports. New tools need a server contract and plugin dispatch registration.
Declare new Lightroom globals in `lightroom.yml`.

Read the matching section of [CLAUDE.md](CLAUDE.md) before touching transport,
catalog operations, masks, presets or live testing. Preserve the instance lock,
read-gate/yield invariants and guarded versioned mask writes with readback and
rollback. Preserve the existing approval and install boundaries.

## Validation

- Before every commit, run server `npm run check` and `npm run lint`, then
  `mise run build` and `mise run test`. Run `mise run lua:lint` and
  `mise run lua:test` for Lua changes. Run `mise run skill:test` for skill changes.
- Follow the live manual testing instructions for changes requiring live proof.
  Use an isolated checkout and a throwaway marked catalog. Protect the installed
  plugin with the documented backup and restore, and apply the startup, socket
  and verification steps for the affected path. Keep real catalogs and any
  materials without permission out of tests and Git.

# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Keep web UI authentication at the StartOS reverse proxy** (`addSsl.auth` in `startos/interfaces.ts`); don't add an in-container auth layer or a sidecar proxy. `UPDATING.md` § Removing the auth gate lists what to delete when upstream ships auth.
- **Don't add package-side RNS configuration.** MeshChat's Interfaces page owns `.reticulum/config`; `reset-interfaces` is the only other writer, and only to strip a definition that stops the service starting.
- **Never change `rnsPort`.** Users' TCP Server Interfaces listen on it, and the package can't rewrite their RNS config to follow it.

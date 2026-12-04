# GuardianFX plugin registry

Signed catalog of plugins the GuardianFX core does not ship. The core reads
`registry.json`, verifies it against the Ed25519 key it ships with, then
downloads each plugin folder and checks its per-file digest before installing.

| Plugin | Type | Permissions | What it does |
| --- | --- | --- | --- |
| `usb-audit` | device_management | system.inventory | Recorded USB storage devices plus removable drives mounted now. |
| `scheduled-tasks` | optimizer | system.inventory | Scheduled tasks with state, author and command; flags non-Microsoft ones. |

Built-in plugins (LAN Patrol, temp audit, finding triage, startup, disk, privacy,
listening ports, executable hygiene, device profile) ship with the core and are
deliberately absent here.

## Licence

MIT, see `LICENSE`.

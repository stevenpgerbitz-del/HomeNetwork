# Build 2C.2 — contextual wizard wording

Source commit: d4194e98ebcbc8d3e88a48453d83b16a11d489fe.
- Router connection prompt names the previously selected internet equipment, or its entered manufacturer/model.
- Hide the question for combined equipment, no separate router, unknown router choice, or local-only networks.
- Syntax and mock logic/markup checks passed; actual browser interactions and Pages deployment pending verification.
- Backlog: standardized per-band Wi-Fi dropdowns, DHCP scopes/reservations/exclusions/options, contextual equipment labels throughout remaining wizard stages.

# Build 2C.1 — polish update

Source commit: d0b701c4ef249fa0eacbc87db92164a4fd957814.
- Friendly dashboard labels and separate Internet, Local network and Wi-Fi cards.
- Completed setup banner removed from Home; review setup remains available in Settings. Unfinished setup still offers resume.
- Advanced hardware, IP, operating mode, wireless, DHCP, and Wi-Fi/guest settings organized into smaller collapsible groups.
- Network wizard header and action footer stay in place while question content scrolls.
- Existing schema, local-storage key and functionality retained.
- JavaScript syntax and mock DOM tests passed for dashboard, offline mode, completion/resume, advanced sections, wizard markup, and schema validation.
- Real mobile layout and Pages deployment still require confirmation. Export backup before testing. No passwords collected until secure storage is available.
- Next: Build 2D — switch configuration, visualization and orientation, followed by port/device migration.

## 2C.1 acceptance checks
- Refresh and confirm Build 2C.1.
- Home displays friendly labels and grouped cards; no raw program keys.
- Completed wizard is available in Settings, not promoted on Home.
- Unfinished setup can resume.
- Open advanced sections on phone and confirm navigation remains visible and fields remain editable.
- Verify saved inventory, port assignments and maps are unchanged.

## Previous build and backlog
# Home Network Audit — coordination

## Current build: 2C
Source commit: 8612f7ed8bbacdd5604dfe870a58137bec84304a.
Focus: refine the top-down network setup and capture actual device relationships.

- Network name first, internet availability second. Local-only networks skip WAN and backup questions.
- Internet type and provider, equipment type, then optional advanced WAN settings (DHCP, PPPoE, static, PPPoA, etc.) and equipment details.
- Router/mesh/firewall selection, connection medium and optional model, IP and network settings.
- Conversational backup question; optional provider, type and manual/automatic failover.
- Switch setup before additional mesh units; port count, connection, management type and optional details.
- Wi-Fi name, optional advanced settings (security, bands, channels, widths, guest/IoT names and isolation).
- Ask number of additional mesh units, then each unit's room, medium, parent device, switch port if applicable, and optional advanced details.
- Recorded connections appear in Maps. Existing occupied ports cannot be overwritten; port migration remains a future feature.
- Back, progress indicator, Skip, Save & Exit, resume. Old numerical 2B resume position restarts at network name, but existing records are retained.
- Existing schema 1 and local storage key retained. No household data published.
- Password entry deliberately deferred until encrypted storage is implemented. Multiple Wi-Fi profiles, full interactive physical maps, and multi-switch creation in wizard remain future refinements; existing switches can be selected as parents. Wizard creates/updates one primary switch map. Main app supports multiple switch maps.

## Verification
JavaScript syntax and mock DOM data tests passed: offline branch, WAN static fields, router-to-modem, switch creation/idempotency, two APs, Ethernet port assignment, wireless parent, occupied-port protection, map render and schema. Final conditional-field patch syntax passed. Real browser/mobile interactions, existing inventory import on phone and Pages deployment not independently verified.

## User test checklist
1. Export private backup; refresh and confirm Build 2C.
2. Test network name and internet Yes/No path; confirm No skips WAN.
3. Try advanced modem/WAN and router settings; verify details in main app.
4. Confirm switch comes before additional mesh; test switch port count and connection.
5. Test Wi-Fi advanced settings.
6. Add two APs: Ethernet via switch with a known free port, wireless via router.
7. Check occupied ports cannot be reassigned; check Maps and saved AP profiles.
8. Test Back, Skip, Save & Exit and resume. Verify prior records and backup export.
9. Report any confusing wording or layout; visual polish remains pending.

## Next priorities (subject to testing)
- Standardized device, WAN/router and switch settings; switch visualization, rotation, moving equipment and migration planning.
- Patch panels, six-point cable labeling, owner and room records and photographs.
- Applications, storage, config file backup/history and encrypted credentials with reveal.
- Interactive physical/logical/cabling maps, dedicated location view.
- Further household/device wizard, multiple switches and Wi-Fi profiles.
- Required reports, printable labels and complete documentation binder with rationale, recovery instructions and revision history.
- Maintenance, recovery and migration planning; appearance and accessibility polish.
- Future: label recognition, discovery, SSL and service checks.

Keep changes incremental. Capture ideas in backlog. Never publish private inventories, photos or credentials.

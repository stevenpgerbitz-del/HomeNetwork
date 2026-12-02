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

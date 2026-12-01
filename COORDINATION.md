# Home Network Audit — coordination

## Current build: 2B
Published source: commit 68874355cacc5cac17285d4d789fc57463be0c54.
Focus: beginner-friendly, top-down guided setup and smaller device entry screens.

- Network setup starts with connection type, provider and equipment, then optional backup WAN, Wi-Fi, access points and switch.
- Skip or Save & Exit at each setup step; resume from Home or Settings.
- Device wizard: type, name, owner/location, connection. Existing owner names and generic room choices appear in dropdowns.
- Existing device editor collapses technical fields under Advanced details.
- Existing schema 1 and local-storage key retained; no private household inventory in repository.
- No real network discovery or secure credential storage yet. The setup wizard records a basic inventory, not a complete automatically wired topology.

## Verification
JavaScript syntax and mock DOM initial render passed. Mock data tests confirmed modem/router/switch creation, 24-port map, duplicate prevention, room choices and schema validation. Actual mobile/browser and GitHub Pages deployment not independently verified.

## User test checklist
1. Export a private backup before testing.
2. Refresh site; confirm Build 2B.
3. Start network setup and choose WAN type.
4. Skip an optional question; Save & Exit and resume.
5. Verify existing devices, port assignments and cable records remain.
6. Add a device using the new wizard; test owner and room dropdowns and custom values.
7. Edit a device; check Advanced details, save, and verify existing values.
8. Export and re-import a test backup only if desired (import replaces local inventory).

## Next priorities (subject to testing)
- WAN/router configuration details, standardized equipment fields.
- Switch graphics, orientation, port moves and switch migration.
- Patch panels, cable mapping and six-point label checklist.
- Detailed device and location profiles, photos and linked owner/room records.
- Applications, storage, configuration backups and protected credentials.
- Interactive physical, logical and cable maps.
- Reports, printable labels and complete documentation binder (required for release).
- Maintenance, recovery planning and final usability testing.
- Future: label recognition, discovery, certificate and service checks.

Keep changes incremental. Record ideas in the backlog rather than implementing every suggestion immediately. Do not publish private inventories, photographs or credentials.
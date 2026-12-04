# Build 3C.4.3 — Direct category entry

Source commit: 54aff20cc0f22539630208448051ec803634cdc3.
- User requested all Devices categories support direct entry if the network wizard is skipped, with the same centered Add button as Internet. Every empty category now has a single centered contextual Add button; populated categories retain top Add/Edit action. Internet direct editor unchanged.
- Easy category add uses compact single-screen form: name, relevant type only when category has multiple types, optional owner/room and connection. Duplicate names require confirmation; Ethernet follow-up connection remains optional. Switch and patch-panel categories use direct name, required actual port count (1–96), required arrangement, optional room; panel socket type optional/Not sure. Initial mounting horizontal (editable/rotatable later). Switch uses existing switch-map record model, does not automatically create separate device asset. Patch panel uses existing configured asset model. Advanced category actions retain previous detailed setup. Main Add Device and Rooms/People add flows remain unchanged. No full network setup prerequisite or setup progress mutation.
- 81 simulated checks passed across all 12 categories: single empty action, no wizard launch, contextual type validation, switch/panel map creation and bounds, duplicate panel guard, backup validation, populated actions, advanced paths and no mutation during planning. Real form submission, browser sizing and persistence still require testing. Switch/patch add actions reached from other views retain existing workflows; this pass targets Devices categories.
- Test on private backup: Easy → Devices → empty category → centered Add button, save and verify record appears; add switch/panel with actual port count/layout; verify maps and unchanged wizard progress. Rollback source: dbd00fc330a4982546e6f0cb2a43f1e1a4343754. No household inventory committed.

---

# Build 3C.4.2 — Direct internet provider entry

Source commit: dbd00fc330a4982546e6f0cb2a43f1e1a4343754.
- User requested filling Internet without running the setup wizard, specifically a centered Add your internet provider button. Empty Internet category now has a single centered add button, replacing Network setup action. When providers exist, top action becomes Edit internet providers. Compact direct form records provider name, optional connection type and optional expandable backup provider/type. Save updates existing network fields, preserving other network settings and setup progress. Provider names can be edited; clearing an existing active provider requires confirmation. At least one provider name required. Local-network-only status can be changed by adding a provider. Advanced full network editor remains available separately.
- 14 simulated checks passed: single centered action, direct editor, primary/backup, preservation of technical fields and wizard progress, empty guard, backup removal, no mutation during planning. Browser form submission and persistence need user testing. This form records provider information, not connectivity or failover configuration; does not configure actual equipment. Rollback: aabdca2cc7d50a28afd5a3cce900d97d05bd0f6c.

---

# Build 3C.4.1 — Consistent category navigation and device setup

Source commit: aabdca2cc7d50a28afd5a3cce900d97d05bd0f6c.
- User requested consistent page layouts and flow, particularly Easy mode, after screenshots showed three Network setup buttons, redundant Rooms/People navigation and search on individual categories, and duplicate switch add actions. Reviewed main page renderers, inventory categories, specialized equipment maps, settings, device setup and network overview.
- Category pages now share headings, one primary contextual action, All categories navigation, illustrated empty states and compact cards in Easy mode; main inventory retains search and Rooms/People shortcuts. Internet uses friendly title in Easy, shows active primary/backup records only, one Network setup action. Switches retains physical maps with one Add switch action; separate switch asset creation remains available in Advanced. Patch panel setup remains dedicated, cable inventory shortcut in Advanced. Category labels in Easy use plain language, technical names preserved in Advanced. General inventory cards include owner and location; technical record lists retained in Advanced.
- Generic Add device now uses compact illustrated picker (common/more/streaming), matching Rooms/People style. Category-specific add skips type step when exactly one allowed type, otherwise shows only relevant types. Back, optional room/owner, explicit connection, save and finish later, duplicate name confirmation. Generic Home add no longer inherits previous category. Existing specialized switch and patch panel creation retained. My network Easy summary shows recorded provider/router/Wi-Fi rather than addressing details; Advanced retains full technical summary.
- 46 simulated checks passed across all 12 category views, counts, provider conditions, empty states, card metadata, search, equipment maps, mode-specific tools, wizard choices and unchanged inventory. Actual browser interaction/layout, save/Back, refresh, setup and print regression remain untested. This is a category/entry flow consistency pass, not a claim every dialog and technical view has received full visual QA. Core Maps, setup wizard, advanced editors and other specialized views still need release testing. No private household inventory committed.
- Test Easy Home → My devices → Internet, Modems, Routers, Switches, Patch panels, Entertainment and a populated category; add a test device using contextual action, check Back and save-later; switch Advanced and verify technical actions available. Export private backup before editing actual inventory. Rollback source: 354e2b13ed68d08d4a0e8bdee3a78b206a0703f0.

---

# Build 3C.4 — Easy/Advanced home dashboard

Source commit: 354e2b13ed68d08d4a0e8bdee3a78b206a0703f0.
- User approved the proposed simpler homepage. Easy is the default; separate local presentation preference KEY+'-experience' remembers selected mode, independent of audit JSON. Switch modes from Home or Settings; return to Home after switch. No changes to stored network inventory or backup schema.
- Easy homepage shows network name, recorded device count, concise start/resume setup card (hidden after setup completed), six shared grid tiles for Rooms, People, Devices, Network map, My network, Add device. My network opens recorded network summaries and setup. Technical dashboard with port counts and network configuration remains in Advanced mode. Settings always offers backup/import/print; technical inventory tools and direct network editor displayed in Advanced. Easy Maps retains physical switch/panel maps and wiring view, hides top-level advanced cable mapper and cable-label inventory shortcuts; existing context-specific Advanced settings and topology tools remain reachable. This is progressive disclosure, not a security boundary or full global field-level gating. Setup wizard itself remains unchanged. Print keeps prior technical overview and map regardless of selected mode.
- 25 simulated checks passed: default mode, six actions, counts and setup state, mode persistence, advanced dashboard, settings and maps visibility, network view, retained backup/print paths, unchanged inventory. Real browser layout, refresh persistence, navigation and printing still need user tests.
- Test Home → Advanced mode → Switch to Easy mode, refresh, verify same devices and rooms, use My network, Settings backup, Maps and port connections. Export a private backup before actual edits. Rollback source: 546c39b37076d2ac62f6b2880a93c1143874ceb4.
- Remaining release work: refine mode-specific detail screens and setup, owner-filtered maps, device identity, backup/restore and print testing, accessibility and responsive validation. Keep simplicity and consistency. No private inventory committed.

---

# Build 3C.3.6 — Category grid and consistent device widths

Source commit: 546c39b37076d2ac62f6b2880a93c1143874ceb4.
- User approved the fine tweaks discussed from screenshots: replace long Devices category list with same shared centered icon tiles as Rooms and People; keep individual device cards at a consistent width even when there is only one device.
- Devices category overview reuses inventoryGroupTile and room-home-grid. All existing categories, counts (including switch port maps), search, category actions and equipment detail views preserved. Rooms/People detail device grids now have four columns on desktop, three at <=980px, two at <=740px and one at <=370px for narrow-screen usability. A lone card no longer expands to fill the desktop row. No change to stored records or connection behavior.
- 14 simulated checks passed: category coverage/counts/actions, shared grid, search, category drilldown, WAN and switch detail views, single shared device, room device and no inventory mutation. CSS fixed grid verified in source; real browser sizing and touch behavior still require testing. Rollback source: 8619b241bf4d4a00f7509389827c16686b298971.
- No private inventory committed. Next milestone after testing: Easy/Advanced mode. Keep Version 1.0 scope bounded.

---

# Build 3C.3.5 — Consistent People and Rooms tiles

Source commit: 8619b241bf4d4a00f7509389827c16686b298971.
- User compared the new Rooms grid with older horizontal People cards and approved matching the layouts. Both now use a shared tile-rendering function and existing responsive grid CSS (three desktop columns, two mobile). Centered icons, name and count; person, home/shared household and unknown owner icons remain distinct. Existing room-specific icons, navigation, counts and record keys retained. No inventory changes.
- 14 simulated checks passed: shared layout, counts including empty groups, encoded names, distinct icons, safe escaping, unchanged detail actions and inventory. Actual browser/mobile visual test still required. Rollback source: 1da67de480c54f377340a6c06cff6f033a1f1884.
- Continue using shared components for equivalent screens. No private household inventory committed.

---

# Build 3C.3.4 — Room tile redesign

Source commit: 1da67de480c54f377340a6c06cff6f033a1f1884.
- User described room cards as clunky and approved the centered room-specific icon preview. My rooms now uses centered tiles with larger recognizable icons, consistent spacing, name and device count. Three columns above 550px, two below. Existing room keys, records and actions retained. Portable group display label shortened to Portable devices; stored designation unchanged. Unknown location stays separate. People tiles unchanged.
- Room icon inferred from name only for presentation (bedroom, living room, utility, kitchen, dining, office, bathroom, garage, outdoors, basement/floor, fallback door). Custom names may use generic icon; no inferred location data.
- 24 simulated checks passed: icon selection, grouping, encoded names, accessible counts, empty rooms, fallback, unchanged People layout and room detail, no data mutation. Browser layout and touch testing still required. Rollback: 7abb1ffe03ae9a008a0e09f8c329095c553b0348. No actual household inventory committed.

---

# Build 3C.3.3 — Streaming device choices

Source commit: 7abb1ffe03ae9a008a0e09f8c329095c553b0348.
- User requested Roku, Fire TV Stick and Chromecast device choices. Added those plus Apple TV and Google TV Streamer; generic Streaming device retained and labeled Other streaming device in dedicated six-choice room/people picker. All types grouped under Entertainment with TV icons. Common six-device screen remains unchanged except Streaming devices shortcut; More device types retains remaining equipment. Back restores streaming category for selected type. All type selectors accept new values; existing generic device records unchanged. No automatic manufacturer, connection or location assumptions.
- 26 simulated checks passed: type coverage, category/icon grouping, six-choice screens, selected type preservation, edit fields and legacy record retention. Actual browser navigation and saving still need testing. Test My people or My rooms → Add device → Streaming devices → choose type → name and optional owner/location → connection → Save. Existing records can be edited manually to select specific streaming type. Rollback source: 1d79142953c5ec7627b344a063a51f0d581a6a18.
- No private household inventory committed. Keep global Easy/Advanced mode and map filtering as next-stage work.

---

# Build 3C.3.2 — Portable devices

Source commit: 1d79142953c5ec7627b344a063a51f0d581a6a18.
- User pointed out laptops and wireless devices often have no fixed location; approved distinction between a known room, intentionally portable, and location not recorded. Device add/edit room selectors offer Portable / no fixed location. No automatic portability inferred from device type or connection; existing records unchanged. Store the explicit human-readable portable value in existing location field (no schema migration), not as a newly created room. My rooms groups portable devices separately from unknown locations; portable group is informational, not a physical room. People View continues to show devices regardless of location.
- Physical cable location selectors exclude portable as a normal room choice; new mappings do not copy portable device designation into physical cable location. Existing legacy values are preserved. Fixed infrastructure edit selectors omit portable unless already recorded; generic add device paths allow it. Fixed room assignments remain optional.
- Also corrected shared room card rendering to always show owner in Room View (avoid array index being interpreted as People View flag).
- 17 simulated checks passed: groups, owner preservation, picker and edit behavior, portable card, physical location separation, cable mapping, backup, no rendering mutations. Browser test still required. Test My people → device edit → choose Portable / no fixed location → save; verify People and Rooms views, unknown distinction and room reassignment. Rollback: 0663e38889ebaab22dee14f9b0501eafddf767a3.
- No private data committed. Global Easy/Advanced mode and filtered maps remain subsequent work.

---

# Build 3C.3.1 — Compact device cards

Source commit: 0663e38889ebaab22dee14f9b0501eafddf767a3.
- User screenshot showed the Connection button breaking its last letter onto a second line and tall cards in People View. Apply same refinement to Rooms and People shared cards: smaller icon alongside device name/type, separate owner/location row, connection type, compact Connect button and 44px icon-only Edit control with accessible name/title. Equipment cards retain Details action. Bottom action rows align using flex layout; labels do not split mid-word. No changes to connection data or behavior.
- 10 simulated markup checks passed (short label, existing action, accessible edit, owner/location, connection type, compact heading, equipment details, escaping). Actual browser sizing and touch behavior still require user testing. Rollback source: 93a82b0c6b01edc4e97ab047ab0847788cbca76e.

---

# Build 3C.3 — Context-first simple connections

Source commit: 93a82b0c6b01edc4e97ab047ab0847788cbca76e.
- User made simplicity the #1 rule, citing the friend's simple workflow. Basic documentation asks only equipment type, equipment name and actual port. Wire labels, configuration, verification and other technical fields belong in advanced tools. Start wherever the user is: switch port asks where the port goes; patch panel port asks switch or endpoint; device asks where it connects. No need to choose a mapping direction manually.
- Switch port opens compact destination menu (Computer, Switch, Patch panel, Router, Other device, Nothing / not sure); existing paired switch editor handles switch-to-switch, excluding self. Equipment dropdown and actual port dropdown where applicable. Other device allows existing record or new named device. Advanced settings opens previous full port form. Patch port opens simple switch/device selection with original labeling editor behind Advanced settings. Device cards in Rooms/People and Devices have Connection action. After adding an Ethernet device, optional immediate switch/panel connection or Do this later. Wi-Fi room remains optional; ownership, location and connection independent.
- Same cable records, stable IDs and existing mapping validation. Device → panel port first, then panel port → switch port later completes same record; reverse order supported, with panel-only switch port marked assigned and destination showing panel/port until device recorded. Direct device-to-switch supported. Unknown connection becomes Ethernet only upon explicit physical link. No label required; label status remains unknown for new basic records. Preserve existing cable details and refuse conflicting, occupied, restricted, wireless or ambiguous records. Separate existing cable records are not automatically merged; review in advanced tools. Existing mapped connections cannot be cleared using simple status menu. Advanced mapping can complete a matching panel-only destination.
- 22 simulated checks passed: both partial orderings, same cable ID, preserved owner/location, no label, direct path, conflict/reservation/wireless guards, compact menu content and inventory entry points, valid backup. Browser interaction, persistence, dropdown sizing and advanced regression still require user testing. This is progressive disclosure on port/device screens, NOT yet a global Easy/Advanced mode. Paired switch details remain separate, and existing wired paths are single-interface records. Labels on physical switch ports and panel-only destination text need review if renamed or deleted; no new automatic merge or unlink workflow in this build.
- Test from a device to panel 12, then panel 12 to a free switch port; verify one cable record and both maps. Repeat in opposite order, check direct computer or dock and switch-to-switch. Export private backup before actual edits. Rollback: 75730bbf99c76eaeb7efd3792a7eb8f295334064.
- User's big-picture release requirement: filter network maps and reports by individual owner or show the whole household, including recorded infrastructure paths and unknown connections. Preserve shared equipment context and allow room optional for mobile Wi-Fi devices. Map filtering and full connected overview remain future build items, after simple connections are tested. Do not infer AP associations or physical topology. Keep scope bounded; advanced mode houses labels, technical network/router/switch settings. No private household inventory committed.

---

# Build 3C.2.1 — Paired switch-port links

Source commit: 75730bbf99c76eaeb7efd3792a7eb8f295334064.
- User requested fix for multi-switch documentation, including a downstream switch with a laptop dock. Maps → tap port → Connect to another switch → select actual target switch and port → Save connection. Both endpoints updated atomically with peerSwitchId and numeric peerPort on existing port records; no separate devices required. Existing roles retained; do not infer upstream direction. New links are assigned, with existing role retained where recorded.
- Existing matching one-sided destination notes / matching switch asset assignments without conflicting topology references may be converted only with confirmation. Generic switch/uplink notes also require confirmation. Other assigned, restricted, labeled-empty, cable-referenced or device-upstream-referenced ports are blocked. No accidental overwrite. Self-links and redundant paths in the paired-link graph rejected for now (LACP/STP/redundant topology later). No live physical verification.
- Both switch maps and tooltips display peer name and exact port; topology has one row per pair. Room/People device connection details show neighboring switch links for assigned switch ports without inferring direction. Tap paired port to inspect, jump to other end or remove both endpoints. Removal preserves equipment and unrelated ports, clears connection-specific fields; existing physical cable records and upstream references block removal. Paired ports cannot be migrated, assigned via ordinary cable mapping, legacy cable form or setup device assignment. Switch deletion blocked while linked, count reduction existing guard. Import validates reciprocal references and assigned endpoints, old backups still supported.
- 28 simulated checks passed: legacy conversion, reciprocal records, preservation of dock port, immutable plan, import validation, occupied/range/self/duplicate/redundant guards, reserved/cable/upstream guards, unlink, labels, topology and device connection detail. Real browser form submission and persistence remain untested. Paired port specification editing and full multi-hop trace visualization are not yet supported; remove/recreate for paired link migration. Existing conflicting legacy upstream/cable records must be reviewed separately rather than overwritten.
- Test Maps → main switch port 24 → Connect to another switch → choose second switch and actual port (do not infer port from screenshot) → Save. If an old matching uplink is present review conversion confirmation. Check both maps and topology. Record dock on a free downstream port as an ordinary device; view connection from its Room/People card. Export private backup before edits. Rollback: e0b2a2a2ab9d3850a113b8e069e4612dee3e6cf7.
- No actual household inventory committed. Keep Easy/Advanced mode as next candidate after user tests.

---

# Build 3C.2 testing finding — switch-to-switch links

December 3, 2026: user could not connect a second 5-port switch to the first 24-port switch's port 24 in Maps. Existing port editor supports a device asset or free-text destination, but not a paired switch-port reference. This is a core 1.0 documentation gap, not user error. A one-sided destination note is a temporary workaround only; do not assume the remote port from the screenshot.
- Prioritize a separate switch-to-switch connection refinement before Easy/Advanced work. Proposed UX: tap a port → Connect to another switch → select target switch and exact target port → review/save both ends. Show linked switch and port in both port views and topology. No duplicate device assets or inferred endpoints. Preserve roles separately: downstream and uplink are topology designations, not automatically determined by port numbers.
- Need explicit review of atomic save/unlink, occupied/restricted/unverified ports, existing cable and device assignments, legacy one-sided notes, migration, deletion, count shrink, backup import validation, and avoiding self-links/accidental loops. Preserve existing mapping logic and require intentional review for existing uplink replacement; do not silently overwrite.
- No source changes in this note. Browser screenshot confirms the existing maps UI but does not confirm the physical remote port. Preview and test incremental refinement before shipping.

---

# Build 3C.2 — People View

Source commit: e0b2a2a2ab9d3850a113b8e069e4612dee3e6cf7.
- User said the smaller Build 3C.1.1 form was better and approved moving to People View. Preserve compact, illustrated, plain-language interactions.
- Home and Devices now have My people. Group existing device records by recorded owner, case-insensitive; retain Shared household as a distinct group and Owner not recorded separately. Optional explicit people list supports adding a person before any devices, and owner pickers include these names. No extra device copies; same stable IDs and records. Existing name-based owner fields remain the source of truth. People names are grouped, not unique identity profiles; same names need distinct nicknames to distinguish.
- Person cards show device count; person detail shows device-type counts, each device's room and connection, and existing Edit/View connection actions. Add device reuses 3C.1.1 compact three-step wizard with owner preselected and optional room picker. Use existing device sets owner only, with confirmation if changing an already recorded owner; does not touch location, port assignment, cable or topology. Shared household works similarly. Unknown owner group is informational, not an assignment target.
- Optional people array validated on import and included in ordinary JSON export. Old backup schema remains compatible. No private household records committed.
- 21 simulated checks passed: group separation and case matching, empty people, escaped action key, locations across rooms, shared actions, picker inclusion, owner/location wizard variants, assignment choice list, nonmutating rendering, backup compatibility, invalid input rejection. Actual form submissions, save/reassignment, and desktop/mobile layout need browser testing.
- Test Home → My people → Add person → Add device or Use existing device → verify same device in Room View and Devices. Check Shared household and missing-owner groups. Export private backup before editing actual records. Rollback source: 037451165c745d5cc74c9cba535ed9bf8cf28ce2.
- Next candidate: Easy/Advanced presentation with shared inventory, subject to user testing. Keep 1.0 scope bounded.

---

# Build 3C.1.1 — Compact room device wizard

Source commit: 037451165c745d5cc74c9cba535ed9bf8cf28ce2.
- User's desktop screenshot showed the Add device form stretching almost the entire screen height with 17 equipment choices above the identity fields. Replace it with a smaller, three-step wizard (device type, name/owner, connection).
- First screen offers six common household device types; More device types exposes all remaining eleven options. All original types retained. Narrower dialog, progress indicator, Back/Next, and Cancel. Unknown connection remains an explicit option. Room remains preselected. Draft values retained when going back; device saved only on final submit. Same existing inventory and stable ID; duplicate-name confirmation unchanged.
- 15 simulated checks passed: common/more choices and full type coverage, separation of questions, restored values, progress and actions, escaped input, wizard opens, no writes on opening, room actions preserved. Browser/mobile sizing, actual Back/Next behavior and save/cancel need user testing. More types screen can still scroll on small displays; no promise that every screen will fit all devices.
- Test Home → My rooms → select room → Add device. Check initial dialog size, More device types, Back, name/owner, connection, Save; verify same device in room and inventory. Rollback source: 8fbb52145d57370af836e33910c0c046b8f735a9. No other feature changes.

---

# Build 3C.1 — Room-first documentation

Source commit: 8fbb52145d57370af836e33910c0c046b8f735a9.
- User requested room-first documentation, device icons, wired/wireless connections, and emphasized the friend's mockup's simplicity for ordinary homeowners. Room View is accessible from Home quick actions and Devices → My rooms. Existing device locations automatically form room groups; explicit room names may be added before devices. Case-insensitive room grouping, no duplicate inventory, unknown locations grouped separately.
- Open a room to see illustrated device cards, owner, connection label and counts. Add a new device with illustrated type choices, name, owner and plain-language connection options (network cable, Wi-Fi, shared dock, not connected, not sure). Or use an existing device and set its location, with confirmation for moves from another room. Moving a device's recorded location does not rewrite cable-route records or port assignments. No new inventory database. Optional rooms array validated and included in existing backup; old backups remain compatible.
- View connection from device card: show actual recorded cable paths, switch-port assignments and upstream equipment; open existing wiring trace for saved cable, or launch existing mapping wizard for a wired device without cable record. Only seed a port when a unique existing assignment is recorded. Do not infer Wi-Fi AP or router; show unknown if missing. Flag wireless records with cable/port assignments for review (multiple interfaces possible). No live discovery.
- 27 simulated checks passed: case grouping, empty/unknown rooms, counts/icons, actual and unknown upstream references, saved cable trace, assigned ports, simple add and existing-device UI, old/new backup validation, navigation entry points, no rendering mutations and connection conflicts. Real form submissions and responsive browser behavior still need user testing. Room View is not yet a floor plan or an outlet inventory; People View and Easy/Advanced mode remain next-stage work. Friend's actual source code not copied into repo.
- Test Home → My rooms → open existing room → View connection on wired/wireless device, add an empty room, add a test device or select an existing unassigned device, verify Devices shows the same record. Export a private backup before testing on actual inventory. Rollback source: b1d9ada1b02c29ecf10d826bfbfc7cffdc1fc734.
- Keep ordinary-user interaction simple; advanced controls remain available separately. Version 1.0 scope remains bounded.

---

# Version 1.0 scope and usability direction — December 3, 2026

User reported Build 3B.4 working. Keep it as the tested baseline. User wants to finish Home Network Audit rather than continually expand scope, and requested an easy setup experience with sufficient advanced features for technical users. Proposed implementation direction for review:
- Easy mode by default: plain-language illustrated setup, room-first documentation, device type/name/owner/location, Ethernet/Wi-Fi/unknown, basic equipment and connection maps, skip unknowns and revisit later.
- Advanced mode: expose detailed equipment, addressing, identifiers, actual port and cable mapping, existing switch/patch-panel controls and other technical fields. Same inventory, same stable IDs, same maps; switching modes must never clear, duplicate or hide existing records from exports. Technical fields optional; do not invent missing information. Use progressive disclosure, not two separately maintained applications.
- Room and People views group existing inventory records by location and owner; support multiple devices/outlets per room, shared/unassigned owner, and unknown connection type. Wired devices link into existing cable tracing; wireless associations must be recorded rather than inferred. Manual device identity fields first; multiple interfaces and randomized MACs considered in later discovery work.
- Proposed 1.0 release gate: easy setup and advanced editing, Room/People views, manual device identification, existing physical wiring and logical maps, cable tracing, backup/restore, printable reports, responsive accessible polish, desktop/mobile tests. No automatic scanning, broad router integrations, advanced VLAN/LACP/STP management, or separate installer workflow required to ship 1.0. Preserve those in future-release backlog. Encrypted backup and credential handling require security review; avoid storing credentials merely to meet release scope.
- Next incremental build candidate: Room View using existing inventory, followed by People View and easy/advanced presentation. Preview one change at a time and test each build. No application source changes in this coordination update; exact mode controls and release gate remain proposed pending review.

---

# Build 3B.4 — full cable path visualization

Source commit: b1d9ada1b02c29ecf10d826bfbfc7cffdc1fc734.
- After the successful 3B.3.1 desktop wiring test, user authorized proceeding and delegated decisions about ideas from their friend's Network Setup Wizard mockup.
- Preserve the tested physical switch/panel SVG, lead geometry, port migration, storage schema and cable mapping workflow. Selecting a saved cable now opens an illustrated full-path diagram immediately below the equipment diagram, with switch/port, patch panel/port and socket label, wall outlet ID/location, and endpoint name/type/location. Tappable known switch and panel ports open original port editors, outlet opens the cable mapping wizard, endpoint opens existing device editor. Direct routes omit panel/outlet; uncertain routes and missing references show unknown nodes and dashed links. Conflicts remain flagged and all path segments marked for review. Solid lines signify recorded path, not a live test or cable certification.
- 41 simulated checks passed: complete path and recorded IDs, partial and unknown paths, direct route, legacy panel name, duplicate conflict, escaped input, edit actions, selected/cleared view, port updates, no data mutation. Actual browser/mobile rendering and navigation still need testing. Full path is a separate selected-cable diagram below the physical equipment SVG; no literal continuous line joining the two diagrams yet. No private inventory or friend's source code published.
- Test Maps → Wiring view → select a saved cable → inspect the full path below; tap switch/panel/device nodes; confirm unknown outlet is shown as incomplete; try direct path and Clear selection. Rollback source: 7ba3d381552b71123cc776cb82115a826be167c4.

## Agreed collaboration backlog
- Adapt ideas from friend's mockup (independent implementation; obtain permission before copying actual source into public repository): 3C.1 illustrated wizard choices, plain-language hints, larger touch targets; 3C.2 room-first documentation with multiple outlets/devices per room and bulk panel labeling; 3C.3 still-to-check list, occupied-port names, planned/installed distinction. Keep actual equipment sizes unknown until documented, no four-switch cap, separate PoE and management type, do not assume wireless backhaul. Build 5 encrypted backups after security review; Build 6 logical map alongside existing physical view, potential speed-capability warnings distinguished from negotiated speeds; Build 10 responsive aesthetic polish with accessible symbols/text alongside color. Keep customer installation workflow for separate installer project.
- User prefers incremental builds and preview/testing before next change; do not replace the current app/data model with mockup.

---

# Build 3B.3.1 — correct visual cable lead routing

Source commit: 7ba3d381552b71123cc776cb82115a826be167c4.
- User's live desktop screenshot showed switch port 7's line emerging below port 8. The previous SVG used the correct port center but drew behind the socket in the next row, creating a false visual endpoint.
- Increase column spacing in Wiring view only. Leads from ports facing the gap exit directly; ports with an intervening row exit sideways into a dedicated inter-column gutter, then run to the connecting lane. Apply symmetrically to switch and panel, respecting rotations and physical layouts. Draw visible endpoint dots on the actual port boundaries; selected cable rendered last. Narrow line hit area to fit the gutter.
- 405 simulated geometry/render checks passed: explicit 7-to-panel-2 case, 16 combinations of layout/orientation, 192 connections checked for correct endpoint boundaries and no unrelated port rectangle intersections, visible endpoint dots and no inventory mutations. Live desktop/mobile visual verification still needed. Shared routing gutters may overlap with dense rotated equipment; use Trace only to isolate a cable. No cable record, port assignment, physical equipment view or migration changes. Rollback source: e7a9ba8c7c257cf21b1f61af06f4e9456668b4b8.
- Test Maps → Wiring view, verify 7's cable leaves 7's side, not 8's bottom; click and trace. Confirm port 6's line remains correct.

---

# Build 3B.3 — Wiring View trial

Source commits: 5f73c6c3929a87921ecbe0ef23023f332d9f10a6 and e7a9ba8c7c257cf21b1f61af06f4e9456668b4b8.
- User approved stacked switch/patch-panel virtual wiring closet concept after testing 3B.2. Maps now toggles between original Equipment view and Wiring view. Wiring view draws one selected switch/panel pair at a time with real port arrangement and orientation. Scroll for larger equipment. Defaults to a saved connected pair when available.
- Draw SVG cable lines solely from saved cable records with valid unique switch/panel endpoints (stable IDs, or unambiguous legacy panel name). No guessed connections. Duplicate port references, missing/ambiguous equipment, out-of-range ports, contradictory direct routes or conflicting recorded device references are flagged for review, not drawn. Partial/direct paths remain in list and details without fabricated panel lines.
- Tap line or mapped port, or choose saved path in list, to highlight selected connection and its ports and display switch → panel → wall outlet → device path with label status and edit mapping action. Trace-only toggle hides other lines and dims unrelated ports; clear restores view. Unmapped ports open original editors. Keyboard activation on diagram elements. Diagram recalculated on render, including saved migration changes.
- 25 simulated checks passed (24 geometry/render/selection/conflict checks plus partial-only detail check), including exact endpoints, rotation, duplicate suppression, legacy matching, movement following saved records, preserved inventory, and absent equipment pair. Real browser/mobile taps, SVG scrolling, visual density and live Pages deployment not independently verified.
- First version focuses on one switch/panel pair rather than a whole-rack layout. Cable lines are schematic, not physical cable routing or live network state. View/trace selection is session-only. No schema changes or private inventory uploaded. Existing equipment view, mapping workflow and migration safety unchanged.
- Test Maps → Wiring view; select actual switch and patch panel; inspect saved mapped line; click line/port, trace only, clear; inspect partial paths; return Equipment view. Use private backup before testing real moves. Rollback source before this build: f66409892f08921b7fece85763cef472948b2a68.

---

# Build 3B.2 — simpler cable identification and optional verification

Source commit: f66409892f08921b7fece85763cef472948b2a68.
- User found the 3B.1 Cable identification screen confusing and pointed out that actual cables may not be labeled. Approved simplified question, optional labels, type dropdown, separate optional visual verification.
- Ask whether cable has a label: Yes / No / Not sure. Show label entry only for Yes; require actual label only in that case. No and Not sure store an empty physical label and explicit labelStatus (no/unknown); stable internal record ID remains independent. Do not assume a patch panel label is the cable's label. Nonempty duplicate label check remains; multiple unlabeled records allowed subject to original connection conflicts. Legacy nonempty labels treated as recorded, empty labels as unverified; no forced relabeling.
- Cable type dropdown (common copper categories, single-mode/multimode fiber, coax, Other, Not sure); Other permits custom type, including prior values. Additional notes optional. No implied certification.
- Separate panel-route label verification step with switch, panel, and wall outlet groups, six original physical check IDs, optional Skip for now; skip retains existing checks rather than asserting verification. Direct/unknown routes omit panel-specific checklist. This is documentation of actual observed labels, not testing or formal compliance.
- Cable inventory filters All, Unlabeled, Not verified; Maps shortcut to combined unlabeled/unverified records. Unlabeled/unknown records have readable titles rather than empty headings. Patch panel preview reflects cable state; physical socket labels remain independent. Complete labels later by editing the existing mapping.
- 30 simulated checks passed: no/unknown/yes states, internal IDs, stable edits, blank-label duplicates allowed, conflict guards retained, category preservation, verification rendering, direct route behavior, filters, maps/patch preview, wizard opening. Actual radio/skip/back navigation and live browser deployment not independently verified. Test from Maps → Start Cable Mapping; choose No, Not sure type, skip verification, review/save, reopen from Cable inventory. Use a private backup before testing.
- Previous source rollback: 569cedd74fc296e33eb03a43ae624061709c1dc4. No migration logic or private inventory changed. Multi-segment identifiers and formal standards references remain future work.

---

# Build 3B.1 — Maps workspace and Cable Mapping wizard

Source commit: 569cedd74fc296e33eb03a43ae624061709c1dc4.
- User approved Build 3A.1, asked where to find Cable Mapping and requested an overview with switches and patch panels together. Maps is now the central documentation workspace, with Start Cable Mapping at top, live switch and patch panel cards, cable inventory link and collapsible existing topology. Home quick action links Maps. Devices still offers original equipment editors. Patch port details link to Map this port when no cable is recorded.
- Six-step bidirectional wizard: starting direction, device or switch, route/panel/wall outlet, opposite endpoint, cable identification/checklist, review. Native radio port maps with dropdown fallback. Unknown endpoints/ports allowed; direct path skips panel. Existing device or add new device inline. Actual cable identifier required; no invented panel labels. Physical panel labels remain independent and visible on port grid.
- Save atomic copy-on-write cable record with stable switch/panel/device IDs, legacy panel name, wall outlet, route, label, category, notes, six-point checklist on panel routes, local mapping preferences. Update an unambiguous switch assignment when device and port known; do not infer upstream direction or overwrite existing logical links. Fill an already-associated device's missing upstream port only. Unknown device does not create a switch assignment. Reject duplicate cable ID, occupied/restricted/conflicting ports, duplicate device assignment or conflicting references. Existing cable records can be completed from inventory; retain known anchors and require review/migration rather than silent reassignment. Legacy manual editor remains; wizard records use wizard for edit. No physical equipment changes.
- Completion screen: Map another device, Map another port, Add another device, Done mapping. Repeat actions reuse last switch/panel and suggest next eligible undocumented port; direction remembered on save. No actual label or port assignments inferred.
- 25 simulated checks passed: canonical path, new and existing devices, partial/direct routes, label/checklist preservation, switch update, original data unchanged before save, duplicate/conflict guards, edit and repeat suggestions, map render. Browser wizard navigation and live Pages deployment not independently verified. Test one real path with exported backup first, then repeat and test switch-first. Existing migration backend unchanged.
- Known first-build limitations: one cable record per switch port/panel socket, no multi-segment identifiers or multiple interfaces per device; full topology trace, advanced remapping/unlinking, fiber/copper certification and standards-specific labeling remain future refinements. Six-point checklist is app workflow, not a compliance certification. No private data uploaded.

---

# Build 3A.1 — physical patch panel port labels

Source commit: ad9feaab9375a476f561d43892f6188ffde6173e.
- User tested 3A and showed a configured 12-port basement patch panel. Requested independent labels such as M, L1, L2, with optional friendly descriptions. Physical port numbers remain fixed.
- Tap a patch panel port to edit Label / Jack ID (32 characters) and Friendly description (160 characters). Save port or Save & next port for rapid sequential entry. Both physical and compact maps display the label, with full label and description in port details and hold preview. Longer labels truncate visually, not in stored data. Slightly enlarge patch-panel sockets only; no switch map change.
- Store optional panelPorts keyed by physical port number on existing patch-panel device. Labels can exist before a cable mapping; label alone does not increment mapped count. Keep cable IDs/labels separate, no guessed labels or automatic mapping. Repeated real-world labels permitted. Prevent reducing panel count past labeled ports. Existing JSON backups remain compatible.
- Syntax and 22 mock checks passed including labeling, trimming, escaping, map display, unmapped count, range/length checks, clear label, existing cable records, shrink guard, editor markup and backup round trip. Actual save/next interaction and visual layout require browser testing. No change to port migration or cable mapping logic.
- Test: Devices → Patch Panels → tap a port, enter actual physical label and description, Save & next port, confirm map and reopened editor; try Compact/rotation and hold. User's actual positions are not assumed.
- Next: Build 3B Cable Mapping wizard with bidirectional start, remembered context, repeat actions, stable references and partial mapping as agreed. Use saved physical labels as suggestions only; don't conflate cable identifiers with port labels. No formal standards compliance claim.

---

# Build 3A — patch panel foundation and port editor cleanup

Source commit: 01e7eff3f578e2ad3e5a5cacd7e9068e7eee09df.
- User confirmed 2D.3.3 port migration works on desktop and mobile on Dec 2. Keep native visual selector; no changes to migration logic in 3A.
- Move existing Port purpose dropdown directly below Connected device in switch port editor. Keep existing terminology and values, no inferred role. Hide unrecorded managed-only duplex/admin/VLAN settings on explicitly unmanaged switches; retain previously recorded values. Connection summaries show purpose, exceptions, recorded power information rather than repeating ordinary defaults.
- Devices → Patch Panels now offers Add patch panel or Set up port map on an existing Patch panel asset. Three-step wizard: equipment/location/media, count/arrangement/orientation, review numbered layout and save. Store optional panel metadata directly on device (no duplicate asset, no new required schema fields), default 12 ports and single row are editable starting suggestions, not detected hardware. Physical and Compact views, rotate, tap cable record, hold preview. Copper/fiber/mixed/not sure. No active-switch configuration on passive panel. Map marks documented cable records; unmapped is not proof of an unused or tested socket.
- Existing cable records matched by panelId if present, otherwise exact existing panel name and numeric position. Ambiguous duplicate assignments visible for review, never silently resolve. Guard against linked panel deletion, name/type changes that would lose existing references, or reducing count below an existing cable position. No data migration or auto-assignment. Original manual Cable runs editor remains available. Maps page links to Patch Panels.
- 83 mock/layout checks passed including 64 count/layout/orientation combinations, legacy assets, mapping state, duplicate and range protection, unchanged data when rendering, port summary and schema compatibility. Wizard interactions and real browser layout remain to be verified by user. No private inventory committed. No formal standards compliance claim.
- Test 3A: Devices → Patch Panels → Set up port map on existing panel or Add patch panel; complete three steps; inspect physical/compact, rotate, tap/hold, edit/reopen. Verify Port purpose visible under Connected device. Export local backup before testing; do not enter guessed patch positions.
- Approved next phase 3B: name **Cable Mapping**. Bidirectional start at device or switch, remember last direction/equipment, optional direct route without patch panel, unknown endpoints and partial mappings, canonical single cable record using stable IDs, visual port selection, existing record matching and explicit conflict handling, location/wall outlet, optional new device, six-point label checklist for applicable path, review and atomic save; follow-up actions Map another device, Map another port (reuse same switch/panel and suggest next eligible port), Add another device, Done mapping. Keep record links synchronized without silently overwriting; support manual edit. Verify applicable ANSI/TIA-606 and ANSI/TIA-568 terminology before finalizing labeling and identifiers. Full mapping wizard is not implemented in 3A; test foundation first.
- Future: trace complete paths, passive copper/fiber details and test/certification records, advanced reporting. Preserve local-first and rollback reference 2D.3.3 commit 3d90943e83b0dd8aecaeef4500140ab20404376f.

---

# Build 2D.3.3 — native visual port selection and diagnostic fallback

Source commit: 3d90943e83b0dd8aecaeef4500140ab20404376f.
- User reported destination selection still did not work after 2D.3.2. Exact local inventory validation error and deployed browser version are not confirmed; public Pages fetch failed from this environment.
- Replace delegated button clicks with native radio inputs styled as the same compact switch grid. Selecting a port immediately highlights it independently of migration eligibility. Revalidate after selection; display exact reason for an ineligible destination and prevent preview/confirmation. No migration validator or data changes.
- Add collapsed native port-number dropdown fallback synchronized with grid, and visible build number inside picker to identify cache/version issues. Preview/back restores selected port. Keep on-demand legend.
- Syntax and 15 mock UI event checks passed: native input markup, change event, selected state, valid preview, unavailable/source protection, dropdown sync, preview/back, unchanged inventory before confirm, and exact conflict diagnostic. Real Android/browser and live deployment remain unverified.
- Retry after refresh to 2D.3.3. If the grid still does not respond, try the dropdown fallback. If a port highlights but validation blocks it, capture the exact text shown below the grid. Do not bypass topology, cable or physical-port safety checks. No private data uploaded.

---

# Build 2D.3.2 — destination eligibility correction

Source commit: 062cd110b596775c6d73fc87af5c2224f79afb64.
- User's mobile screenshot showed all destination ports dimmed when moving a router from port 2. Exact local-data rejection is unconfirmed (private inventory not accessible).
- Same-switch moves/swaps now preserve upstream device/switch IDs, updating only a matching port reference; unrelated upstream topology and pre-existing topology discrepancies no longer block a port-only move. Cross-switch topology checks remain. Conflicting source-port references, duplicate assignments, cable conflicts and unavailable destinations remain protected.
- Ineligible ports are still unavailable for migration, but tapping them explains the validation failure instead of doing nothing. If every destination is ineligible, show the common reason or prompt to tap for details. Valid ports retain the visual picker.
- Syntax and 13 mock checks passed, including representative wizard topology, legacy upstream mismatch, same-switch swap, cross-switch upstream restrictions, conflicting port references, faulty ports and diagnostic markup. First write rejected an extraneous argument; corrected and committed.
- Refresh to 2D.3.2 and retry port 2 → available port. If still blocked, capture the exact message below the picker. No private inventory changes or live phone verification.

---

# Build 2D.3.1 — visual destination-port picker (trial)

Source commit: e74f2340042a07ffcbb2071b0ca909fd36712f8c.
- User found the migration destination dropdown clunky on mobile, approved a compact interactive switch mockup without a separate port-status section, and requested a live trial with possible rollback.
- Replace destination port dropdown with a numbered compact switch grid (eight columns, six on narrow screens), using existing color/symbol conventions, tap selection and a clear outline. Display only selected port number and Available or connected device name (Uplink where relevant). Optional information icon opens color/symbol reference without abandoning selection. Destination switch dropdown appears only when multiple switches exist.
- Source, restricted and otherwise invalid destinations are disabled using existing migrationPlan validation. Occupied valid ports offer Preview swap; available ports offer Use port N. Both lead to the existing preview/confirmation, not immediate changes. Back restores selected destination. No migration logic, data schema or physical view changes.
- JavaScript syntax and 16 mock checks passed: rendering 24 ports, disabled source/faulty/reserved/unknown/admin-disabled ports, valid swap/move, selected styling, concise labels, color reference, no data mutation. Actual mobile interactions, visual rendering and Pages deployment not independently verified.
- Previous source commit e78482a735df7676f501f2f14a9514de987a2b97 is the rollback reference for the old dropdown; revert only the UI change if requested, retaining user inventory and migration safety.
- Test: refresh to 2D.3.1, assigned port → Move / swap connection, choose empty port or occupied port, check selection, info icon, preview/back/cancel, confirm a test move, verify references. Try another switch if available. Existing 2D.3 restrictions still apply. No new project started.

---

# Build 2D.3 — safe connection migration

Source commits: 7d69a4c32b466f6c76de72a44388ffb2807e75a5 and e78482a735df7676f501f2f14a9514de987a2b97.
- Assigned port editor has Move / swap connection. Select destination switch and port, preview, then explicitly confirm move or swap. Only saved port details are used; save edits before starting. Cancel/back does not commit. Confirmation rechecks inventory; storage failure restores prior in-memory inventory.
- Move to available port or swap with occupied port, including supported cross-switch moves. Device IDs, destination descriptions, cable labels and connection purpose travel with connection; update matching existing upstream device references and cable records, preserving other record information. Do not invent missing topology references.
- Socket maximum speed, media, installed transceiver, PoE capability/configuration, duplex, admin state, VLAN notes, physical condition and port notes stay with the physical port. Negotiated speed and actual PoE use/draw cleared at affected ports for re-verification. Warn about different speeds/media, PoE compatibility and existing config.
- Faulty/restricted source can be moved out to available port, but cannot be swapped into. Reject restricted or unverified targets, occupied targets with incomplete records, orphan/ambiguous cable records, conflicting upstream references, duplicate device assignments, self-link and detected circular upstream relationships. Cross-switch uplinks requiring topology changes are deliberately deferred; same-switch uplinks with consistent records supported.
- Direct port edits cannot create duplicate device assignments or silently remove/reassign connections with linked records. Dedicated unlink workflow remains pending. Migration does not remotely reconfigure equipment, does not establish new physical links, and does not infer missing upstream references.
- JavaScript syntax and 43 mock data/logic checks passed across two commits (35 + 8), including move/swap, immutability before confirmation, cable/identity preservation, physical specs, invalid destinations, conflicting references, cycle checks and copy-on-write. One follow-up patch attempt stopped on unmatched redundant anchor before publication; corrected and checked. Real dialog behavior, storage failure path, mobile rendering, and live Pages deployment not independently tested.
- Existing schema and local storage key retained; no private inventory committed. 2D.2.2 screenshot testing accepted by user; keep existing compact/physical views and on-demand port info.
 
## Acceptance / next step
Export a private JSON backup first. Refresh to 2D.3. Open Devices → Switches → tap an assigned port → Move / swap connection. Choose an unused port on same switch, preview and cancel to check no changes. Repeat and confirm if using a test connection. Check moved device/cable labels and original physical settings; test swap with two test connections and move across two switches if available. Check reserved/faulty target blocked, source faulty move allowed, maps and cable records, and persistence after refresh. Avoid changing actual production connections unless intended; app only documents changes. No automatic undo yet; backup or reverse supported moves, re-enter cleared measurements. Next: refine any issues, then Build 3 patch panels and structured cabling labels (verify applicable ANSI/TIA-606 / cabling standards before designing). Future installer app remains backlog only. Keep one project at a time.

---

# Future separate project — field installation documentation (backlog only, December 2, 2026)

Working concept, not started: a simple point-and-click mobile-first installation report app for fiber, cable and other network field technicians, based on reusable Home Network Audit components after the current project is completed.
- Record customer/work order and technician, installed equipment (ONT/modem/router/switch), service entry, device locations, cable paths and both endpoint ports. Capture photos at each relevant step.
- Optional technician notes: what was done, why, customer guidance and recommendations. Record appropriate installation verification/test results when available; do not infer measurements.
- Generate a professional customer-facing report with photos, connections, notes and results, save/print PDF and support email delivery. Explore compatible inventory export for Home Network Audit. Keep workflow simple and offline-capable; protect customer information.
- Potential pilot: user's former employer may be willing to evaluate the app. No commitment or outreach yet.
- Reuse industry-standard terminology, accessibility, data models and reporting where appropriate. Scope and product name to be decided later. No code, new repository or separate development work until current Home Network Audit project is complete and user authorizes it.

---

# Build 2D.2.2 — compact switch view and quick previews

Source commit: 365abf6ed9754251ada826001fd28620af2bf793.
- User approved the physical/compact view concept, a small information icon in place of the permanent legend, and concise long-press previews. Physical remains the default for existing switches; the chosen view is saved per switch, independent of mounting orientation. Compact displays numbered ports sequentially in eight columns (24 ports = three rows), six on very narrow screens. Both use the same records, color and symbol conventions. Physical retains its existing arrangement, rotation and horizontal scrolling.
- Replaced permanent legend with assigned/available capacity summary and restricted/unverified count when relevant. Counts can overlap when an assigned port is restricted. Information icon opens a consistent-size symbol/color reference, also accessible via Settings. Color meanings remain explicitly app conventions, not live equipment LEDs.
- Mobile touch/pen: quick tap edits, 500 ms hold previews, movement beyond 10 CSS pixels or scroll cancels the pending hold. Suppress the click after a successful hold, allow subsequent normal taps. Desktop hover previews/click edits; keyboard focus previews, Escape dismisses. Preview dismisses on outside interaction or scroll. Optional vibration where supported.
- Quick preview includes port number, role/status, recorded destination, condition and relevant condition notes. Ordinary 1 Gbps RJ45 details and PoE omitted; exceptional speed shown with max/link distinction, specialty socket/media and documented installed module shown. Optional installed transceiver/module field in port editor (e.g. 10GBASE-SR); never infer module or negotiated link. Legacy assigned port without explicit condition displays condition not separately verified rather than falsely claiming a physical test.
- Syntax and 26 mock data/markup checks passed, plus 11 simulated gesture checks (quick tap, hold, click suppression, swipe/cancel, hover, keyboard focus and Escape). Initial test runner had a duplicate variable name and stopped before publishing; fixed and retested. Actual touch/browser rendering, accessibility conformance and GitHub Pages deployment remain unverified.
- Existing schema and storage key retained. No personal network data committed. No change to underlying connections, current managed/unmanaged field visibility (previously suggested refinement remains pending), or migration behavior.

## Acceptance / next step
Export a private backup, refresh to Build 2D.2.2. Try Compact/Physical on a 24-port switch, verify assignments and orientation persist after refresh, tap ⓘ, hold an assigned port, tap it normally, swipe the physical view, and test a documented non-1 Gbps or specialty module. Check desktop hover and keyboard navigation if available. Review real phone layout and long-press behavior before advancing. Future accessibility testing should include WCAG hover/focus content behavior and target sizing. Next planned milestone after acceptance: Build 2D.3 safe port move/swap, preserve device and cable references and leave physical port specifications in place. Industry-standards-first policy below remains in force.

---

# Permanent design requirement — industry standards first (December 2, 2026)

- Use applicable published industry standards and recognized vendor-neutral terminology before inventing our own formats, symbols, labels or data models. Verify the relevant standard and revision during feature design; record the references in Help & Reference and implementation notes. Do not claim formal compliance without verification.
- Ethernet and PoE: IEEE 802.3; retain recognizable BASE-T designations, PoE types and legacy amendment references. Separate supported capability, configured settings and observed operational state. Wireless: IEEE 802.11 plus recognized Wi-Fi Alliance names where applicable. VLANs and bridging/STP: IEEE 802.1Q; link aggregation/LACP: IEEE 802.1AX. IP addressing and protocols: applicable IETF RFCs (e.g. RFC 4632 CIDR, RFC 2131 DHCPv4).
- Structured copper/fiber cabling: applicable ANSI/TIA-568 and ISO/IEC 11801 families. Infrastructure identifiers, labeling and records: ANSI/TIA-606; verify applicable class and edition before implementing Build 3. Preserve legacy/custom labels separately from standardized identifiers.
- Use vendor-specific terminology only where needed and identify its vendor. Model-specific port numbering/arrangements should follow manufacturer documentation. Do not imply that an inventory assignment is a live link or that an empty socket has been physically tested.
- There is no assumed universal switch UI color scheme. Build 2D.2.1 uses an application legend inspired by common equipment status conventions; blue uplink, purple reservation and other custom states are app conventions, not IEEE-defined indicators. Verify manufacturer-specific LED meanings if modeling actual equipment. Accessibility target: WCAG 2.2 AA; do not rely on color alone, use readable labels, symbols, accessible names and contrast. No formal WCAG compliance claim yet.
- Where no applicable standard exists, use recognizable common conventions, explicitly document our choices and keep them consistent across the app, maps, exports and reports. Plain-English explanations supplement, not replace, technical terms.
- Apply a standards review to every new build and review existing features incrementally; do not silently rewrite existing inventory or claim current implementation is fully compliant.

Reference starting points: https://www.ieee802.org/3/ ; https://www.ieee802.org/11/ ; https://1.ieee802.org/maintenance/802-1q-2022-rev/ ; https://1.ieee802.org/tsn/802-1ax-rev/ ; https://tiaonline.org/standard/tia-606/ ; https://www.rfc-editor.org/info/rfc4632/ ; https://www.rfc-editor.org/info/rfc2131/ ; https://www.w3.org/TR/WCAG22/ .

This is a project policy update, not an application code change. Build 2D.2.1 remains under acceptance testing.

---

# Build 2D.2.1 — accessible switch management refinement

Source commits: f8fd1c12ecce6a688c21f6f76dd5596a593391ad, b7517e929c97a18e6403a0b32653039484c3a085.
- Shared location picker for switch/device editors and wizard, including existing switch/device/cable locations and new custom locations.
- Unrecorded sockets now default to empty/available. Explicit legacy unknown statuses and existing assignments are retained. Empty does not mean physically tested.
- Connection status is separate from condition: operational, intermittent, faulty, reserved, not tested; administrative disable remains a separate setting. Condition/reservation notes and existing assignments can coexist. Restricted or unverified ports are excluded from ordinary wizard assignments; direct documentation of an existing connection on a restricted port requires confirmation when newly assigned.
- Compact ports retain their original 42 × 54 CSS pixel dimensions. Color and symbol pairs: blue U uplink, green ● assigned, dark slate – available, amber ! intermittent, red × faulty, purple R reserved, near black D disabled, light gray ? unknown. Condition/restriction takes priority. Uplink color is a documentation convention, not a universal hardware LED standard. Accessible names, hover titles, matching connection tags, legend and Settings → Help & Reference → Colors & symbols. No color-only indicators. Accessibility is a permanent project requirement.
- Switch maximum speed/media inherited unless overridden; actual negotiated speed is never guessed. PoE settings shown conditionally: switch budget and explicit default individual port capability, per-port override, recorded draw and use, plus mode/priority/limit for smart/fully managed switches. A switch-wide PoE capability alone does not imply all ports support it. Recorded draw is labeled partial when incomplete; remaining budget is an estimate from recorded data, not live telemetry. Hidden switch PoE defaults preserved.
- Vertical orientations show faceplate at left, switch specifications/legend/connection list at right; horizontal orientations show the same info below; narrow screens stack. No extra socket height. Dashboard capacity counts use implicit empty ports and distinguish restricted/unverified ports.
- JavaScript syntax and 22 mock checks passed across both commits: default empty, speed inheritance, no invented link speed, PoE inheritance/override, assignment and cable label preservation when marking faulty, reservations, empty-port metadata, invalid power values, explicit unknown priority, 24-port rendering, orientation-dependent markup and shared locations, schema compatibility and dashboard. Real browser behavior, mobile appearance, form interaction and live Pages deployment still require user verification.
- Existing storage key/schema retained. No household inventory or credentials committed. This is documentation, not remote switch configuration.

## Where we stopped
Export a private JSON backup; refresh to Build 2D.2.1. Test custom location reuse, port speed inheritance/override, PoE conditional fields, reserve/faulty/disabled states (including an existing assigned port), empty defaults, and rotate horizontal/vertical to check layout and matching colors. Check Settings → Help & Reference. After acceptance, Build 2D.3 safe move/swap with device and cable-reference preservation; physical port specifications stay with the port. Current direct port editing does not yet reconcile all device upstream/cable references; use caution when removing or reassigning existing connections until 2D.3.

## Backlog decisions
- Network-wide VLAN inventory (ID/name/purpose/subnet), access/trunk/hybrid, tagged/untagged/excluded memberships and PVID, LAG/LACP, STP/RSTP/MSTP, mirroring, QoS, port security, SNMP documentation: dedicated advanced managed-network milestone, not 2D.2.1. No remote equipment configuration.
- Full offline Help & Reference: getting started, glossary, switches/cabling, backup and recovery, user manual, what's new. Color customization later. Use Devices in everyday UI, nodes only in advanced topology context.
- Preserve roadmap for patch panels, device profiles, encrypted configuration/credential storage, maps, reports and disaster recovery.

## Earlier checkpoints
# Build 2D.2 — switch and port specifications

Source commit: d1e42a34dfc3fac1b1700e54c0f5cb2c5ba3066d.
- User approved 2D.1 horizontal and vertical faceplate appearance. Persistence after refresh still to be confirmed.
- Switch editor: optional default maximum speed/socket type, PoE capability and total budget, management address, firmware, serial, mounting type. Existing management type retained.
- Port editor: optional maximum speed, actual negotiated speed, socket/media, purpose (including uplink), per-port PoE capability and usage, duplex, administrative state, VLAN notes and technical notes. Defaults do not imply every port supports PoE; individual overrides supported.
- Switch cards display recorded specifications, manufacturer/model text on the faceplate, an uplink arrow, and port specification details for assigned connections. Centered faceplates and overflow-only scrolling hint.
- Existing storage key/schema and port IDs/assignments retained; specifications also recordable on empty ports. Documentation only, not live configuration or discovery. Socket artwork remains generic RJ45-style even for fiber ports.
- Initial patch attempts stopped before publishing due to unmatched source anchors. Corrected patch passed syntax and mock tests: preserved assignments/labels/extra fields, empty-port metadata, defaults, card and editor markup, schema and layout.
- Actual browser/mobile display, resize behavior and live Pages deployment not independently verified.

## Where we stopped
Refresh to 2D.2; Devices → Switches → Edit → Switch specifications. Set model, default speed/socket and optional PoE details. Tap an assigned port, expand Port specifications, record an uplink or speed override, then save and verify existing label/destination. Try an empty port, rotate, refresh, and confirm values remain saved. Export a private backup first.
Next after acceptance: safe move/swap between ports/switches (preserve device identity and cable references; do not move physical port capabilities with a device), then patch panels and cable labeling. Full VLAN configuration, encrypted config backups, and multi-interface support remain future work. No real household inventory committed.

## Earlier checkpoints
# Build 2D.1 — physical switch layout and orientation

Source commit: 6ad6ed9d4a3111221e59828676d354811147e918.
- Build 2C.5 equipment-selection correction accepted by user on December 2. Basic wizard complete for now.
- New physical-style switch faceplate with numbered Ethernet sockets and clear assigned/empty/unverified symbols, counts and accessible labels.
- Four port arrangements: paired (odd over even), reverse paired, sequential two rows and single row.
- Four mounting orientations (0/90/180/270 degrees), saved per switch. Rotate button changes only display coordinates; port numbers and existing assignments remain unchanged. Text remains upright. Wide faceplates scroll horizontally on phones.
- Existing switches keep their stored arrangement, default to horizontal if no orientation exists. Existing inventory schema and storage key retained.
- Syntax and mock tests passed: 112 layout/rotation/count combinations, position uniqueness and bounds, expected orientation coordinates, port rendering/links, assignment preservation and schema validation.
- Generic Ethernet faceplate, not model-specific hardware artwork. Actual mobile/browser rendering and Pages deployment not yet independently verified.

## Where we stopped
User to refresh to Build 2D.1, open Devices → Switches and test the current port map. Rotate four times, confirm the same numbered ports retain their assignments, tap an assigned socket, try alternate arrangements in Edit, verify scrolling and persistence after reload. Export private backup first. No migration or port speed/PoE changes yet.
Next after acceptance: switch specifications and per-port capabilities (speed, PoE, uplink type, managed settings), then safe move/swap workflows preserving device records and cable labels. Continue existing backlog for patch panels, encrypted configuration backups and advanced management. Never publish household inventory or credentials.

## Earlier checkpoints
# Build 2C.5 — equipment selection bug fix

Source commit: 4b7c0552e3c7cbdd814f947429e725ed14b1009c.
- User found that changing Fiber ONT to Cable modem still displayed Fiber ONT in the router connection prompt and network preview. Cause: existing device records retained the original generic name.
- Update automatically generated modem/router names when the selection changes, preserving IDs, links, custom names and advanced details. Display labels use the selected equipment type, including when an old record has a stale generic name.
- Preview avoids duplicate combined-equipment entries and skips equipment that the user explicitly says is not present. Ethernet handoff and unknown equipment do not create a new modem link.
- Syntax and mock checks passed: Fiber ONT → Cable modem, no duplicate device, same upstream ID, legacy mismatch, custom name/model preservation, router type change, Ethernet handoff and schema validation.
- User to refresh and verify Build 2C.5, then use Back to select Cable modem and Next to check the router prompt and preview. No inventory reset needed. Previously entered model/details are retained; review them if the actual hardware changed. Live deployment and mobile interaction remain unverified.
- Build 2D switch management remains next after user acceptance.

## Earlier checkpoints
# Build 2C.4 — final basic wizard cleanup

Source commit: e4126e8b688625cb9c5257a1ac01f0a67bb65e55.
- Reduced information icons: one for a main technical question when useful, grouped help inside expanded advanced sections, and a standalone explanation for backup failover. No repeated help on individual radio settings or IP address fields.
- Short plain-English explanations, with only a small set of important field-level icons retained in the flat record editors.
- Preserved existing dropdown choices, field names, schema, storage key, network records and port assignments. No new feature scope.
- JavaScript syntax and mock tests passed: switch page/section help counts, Wi-Fi and DHCP grouping, help open/close and accessible expanded state, editor help, saved DHCP/radio values and schema validation. Real mobile interaction and Pages deployment not independently verified.

## Where we stopped
Build 2C.4 committed; user to refresh and test Settings → Review network setup. Check help on switch question, advanced switch sections, failover, IP settings, DHCP and Wi-Fi, including opening/closing icons and scrolling. Export a private backup before testing. If accepted, consider the basic wizard complete for now; proceed to Build 2D switch management (physical layouts and orientation, port specifications and PoE, safe device/port moves). No Build 2D code yet. Existing backlog below remains active; encrypted configuration backups and passwords remain deferred pending encryption.

## Earlier checkpoints
# Build 2C.3 — wizard refinement checkpoint

Source commit: f78711992f90eca4fb36fa228edc47a6466f0dd3.
- Added tappable circular information icons with plain-English explanations for switch, router, modem, backup internet, mesh, connection types, ports, management type, IP, MAC, DHCP, DNS and wireless settings. Help stays collapsed until tapped.
- Backup internet wording now asks what happens when the main connection stops working; manual, automatic failover and load balancing choices are explained.
- Switch management type comes first in advanced settings; hide management IP section for unmanaged switches without deleting previously recorded information.
- Standardized Wi-Fi selections: individual 2.4, 5 and 6 GHz radio settings, standard, channel, width, enabled status; security, steering, hidden SSID, guest and isolation selections. Previously recorded free-text values are retained. Available channels depend on region and equipment; this is documentation only.
- DHCP: enabled/disabled/relay, pool start/end, subnet, gateway, primary/secondary DNS, lease (including custom), relay address, exclusions and additional options. Existing range notes retained.
- Added corresponding fields to editable network/device records. Existing storage key and schema retained.
- JavaScript syntax and mock checks passed for help markup, radio options, legacy values, DHCP and radio data persistence, switch help rendering and schema. First patch attempt was rejected before publishing due to an unmatched source anchor; corrected patch passed.
- Real browser interactions, phone layout, and GitHub Pages deployment not independently verified.

## Where we stopped / next
User to test Build 2C.3 by reopening Settings → Review network setup. Test info icons, failover selections, unmanaged/managed switch details, per-band Wi-Fi dropdowns, DHCP mode and lease-dependent fields, and existing records. Export a private backup first.
After acceptance, proceed to Build 2D switch management: standardized switch settings, physical port graphics and rotation, device/port migration. Pending DHCP reservations linked to existing device records (reuse MAC/IP), multiple scopes, and dedicated DHCP management. Pending encrypted configuration backup uploads/history/restore for managed switches, routers, firewalls, APs and other supported devices; do not enable until encrypted storage is implemented. Passwords likewise deferred. Continue contextual help throughout the app, simple defaults and optional advanced sections. No household data or credentials in public repo.

## Earlier checkpoints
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

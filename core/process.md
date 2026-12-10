# Process for a redesign or reskin

### Start with an inventory
**Do:** list every screen, state and popup before changing any (sign-in, sign-up, paywalls, popups, empty and error states included). Screenshot the current app as the baseline.
**Why:** nothing may be missed or deleted. A reskin that forgets the paywall is a bug.

### Design first, get approval, then build
**Do:** make mockups (HTML or images) from the real photos, fonts and logo; show them; build only after a yes. Build one screen at a time and test each.
**Why:** the first reskin pass (colour change only) was rejected and cost a restart.

### Never touch the logo, brand font or brand colour values
**Do:** use the original files and exact hex values.

### Only real data
**Do:** each element lists the API field it uses; if there is no field, don't draw it.

### UI only
**Do:** no backend, API, package, bundle id, dependency or signing changes in a reskin. Keep every feature.

### Test like a user
**Do:** run the app on a simulator or device after every change, tap everything (without writing to production unless it's a test account), and screenshot before and after. Take frames at 0.1s steps for launch and transitions.
**Why:** many bugs only show in motion (ghosting, layout jumps, taps landing on the wrong button).

### Checklist before done
- Every screen from the inventory still reachable; every feature still works.
- Fonts: only display + one body family.
- Spacing on the 8-point scale; no big empty gaps; nothing overlapping.
- Text on photos readable (scrim).
- Sheets frosted, with grabber and dimmed background.
- Haptics on taps; no double haptics.
- Large text size, Reduce Motion, and VoiceOver labels checked.
- Retest after each OS update: permission prompts, larger text sizes, buttons near rounded screen corners.
- Interruptions: a call mid-purchase, switching apps mid-upload, screen lock mid-video, Low Power Mode.
- Cold launch: no flicker or layout jump as data loads.

### Parallel agents: one owner per area
**Do:** give each area to one agent on its own branch; share tokens in one theme file; merge often; each agent uses its own simulator.

### Sources
- Retrospective from the first full app reskin, Dec 2026.
- Test-checklist reels (OS updates, interruptions).

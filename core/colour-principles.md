# Colour principles (core; the actual palette comes from the project theme)

### Colour has roles, not decorations
**Do:** name roles: background, card, text, secondary text, accent (the one action), secondary accent (info/rest), success, destructive. Every colour in the app maps to a role. Dark mode later = swap one set of values.
**Why:** easy theming, and screens stay consistent.

### No pure black
**Do:** text, icons and borders use a deep tinted dark (the theme's ink colour), never `#000`.
**Why:** black looks harsh next to a brand colour.

### Don't strip the brand colour in a redesign
**Do:** keep the brand colours on hero moments. A redesign that only makes everything plain is worse than the original.

### One accent action per screen
**Do:** colour goes on the one main action; secondary actions are quiet.
**Why:** when everything is bright, nothing is.

### Photos need a scrim
**Do:** text on a photo gets a bottom (and top, for the clock) gradient so it reads on light photos too.

### Contrast
**Do:** keep button text bold and large where the fill is light; check about 4.5:1 for small text.

### Glass only where things float
**Do:** strong glass/blur only for floating things (tab bar, sheets, round buttons on photos). Content cards use a quieter material.
**Why:** glass over glass is unreadable.

### Sheets are never plain white over a coloured app
**Do:** sheets use the theme's frosted material, with a grabber, large corner radius, and a dimmed or blurred background (about 25%).
**Watch out:** an opaque subview background hides the frost.

### Sources
- Maz's feedback on the first reskin project; Apple Liquid Glass guidance.

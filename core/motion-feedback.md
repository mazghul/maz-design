# Motion, haptics and feedback

### Short and interruptible
**Do:** most animations 0.1 to 0.5s. Ease-out (for example cubic-bezier(.23,1,.32,1)), never ease-in, never from zero size. Everything can be interrupted.
**Why:** slow or uninterruptible motion feels laggy.
**Example (defaults):** press scale 0.97 over 140ms; menus grow from their button in 220ms; sheets use a 420ms drawer curve and follow the finger; week-picker items enter 40ms apart.

### Don't animate what people do 100 times a day
**Do:** tab switches and chip taps are instant.

### Move along curves
**Do:** movement follows arcs and springs, not straight lines, when it spans distance.

### Reduce Motion
**Do:** with Reduce Motion on, drop scale, zoom and parallax; keep short fades only.

### Only a few things loop
**Do:** a looping or pulsing animation is allowed only for a small live dot or a timer that is up. Confetti only on a major completion.

### Haptics on every tap
**Do:** one global hook for button taps: light for normal, medium for primary buttons, selection for segmented controls, switches and chips; success/error for results. Use a single place so haptics never double up (de-duplicate calls within about 80ms).
**Why:** feel is part of quality; one hook means nothing is forgotten.

### Buttons tell you what happened
**Do:**
- favourite: the heart pops with a haptic;
- Join, Save, Add: spinner then tick, and ignore a second tap while working;
- a finish action that matters: hold-to-fill;
- disabled buttons say why ("Starts 05/01/2027"), not just grey;
- a screen answers within 0.4s, using skeletons in place of spinners.

### No layout shift under a finger
**Do:** reserve the final layout from the first frame (buttons in their final place, disabled until ready); never move a tappable thing as data arrives.
**Why:** a tap that lands on a different button (a tap once started the wrong action) is a bug.

### Don't crossfade between loading and loaded layouts
**Do:** swap instantly when layout changes; fade only content that changes in place.
**Why:** crossfading two different layouts shows doubled titles and offset cards.

### Celebrate completions
**Do:** one haptic and one pop for a finished task or a joined challenge.

### Sources
- Reels on motion timing, button feedback and UX laws.
- Lessons from the first reskin: an accidental tap on a button that moved, ghosting on first launch.

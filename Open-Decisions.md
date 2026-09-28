# Open Decisions

Decisions waiting on Chris, with the linked issue and the options exactly as stated. Each decision has been verified as still open at the snapshot time.

## Menu naming and structure

**Issue:** [#60](https://github.com/threshi-art/infinity-enterprises-site/issues/60) – Publication blueprint and site map

Chris requested a magazine with a cinematic splash, current issue, Editorial Picks, Culture/Motor/Food features, and a coherent section map. The working top-level editorial map lists 14 departments. A full menu need not show all fourteen links at once. Forge is to propose a usable desktop and mobile navigation model with the listed departments discoverable.

The blueprint also waits on an approved department and subsection matrix, and the Music/Ether placement.

## Monthly home picture themes

**Issue:** [#72](https://github.com/threshi-art/infinity-enterprises-site/issues/72) – Content scheduling and 12-month plan

Comment [#issuecomment-5865901892](https://github.com/threshi-art/infinity-enterprises-site/issues/72#issuecomment-5865901892):

Ember has proposed 12 monthly home picture themes for November 2026 through October 2027. Each uses the lighter look from the Ether Room: lit dusk skies, glowing windows, brighter mid-tones, on the violet and navy base. None show real people, brands or logos. The table includes themes like "Rain on the avenue" (November), "Winter rooftop" (December), "Clean slate" (January), and so on.

Chris is to approve or swap the themes. Once approved, Ember will paint them in batches of three, one quarter ahead.

## Ether Room phone playback test

**Issue:** [#55](https://github.com/threshi-art/infinity-enterprises-site/issues/55) – Ether Room phone player is ~170x96px

The live `/ether` page's YouTube player shrinks to about 170x96px on phones, below YouTube's 200x200 minimum. The proposed fix changes the CSS to `width:100%; min-height:200px`. The acceptance criteria include: at 320, 360 and 390px wide, with the player open, the iframe measures at least 200x200 CSS px. The Close player button and track caption stay visible and tappable. At 1440px the desktop player is unchanged.

This is a code fix waiting on Forge, but the real-phone published preview evidence (does it play, is there sound, does Close work) remains an acceptance gate for playback claims. That real-phone test waits on Chris once the fix is live.

# UX laws and the 12 animation principles

Short standard summaries.

## Animation principles (Disney) in UI
1. **Squash and stretch**: deform slightly with speed or impact. Stretch a fast knob or pill about 12% along its travel. Never squash text.
2. **Anticipation**: a small opposite move before the main one. Keep it under 100ms.
3. **Staging**: direct attention to the one thing that matters; dim, blur or still the rest.
4. **Pose to pose**: design the key states first (closed, open), then interpolate.
5. **Follow through / overlap**: parts keep moving and settle after the main motion stops.
6. **Slow in, slow out**: ease at both ends for things already on screen; arrivals use ease-out.
7. **Arcs**: natural motion curves. Split X and Y easing instead of a straight line.
8. **Secondary action**: supporting motion that reinforces the main one and never competes.
9. **Snappy timing**: 150-250ms for most things. Slower reads as lag.
10. **Exaggerated feedback**: confirm important actions clearly, save the exaggeration for rare moments.
11. **Solid drawing**: consistent perspective, light and shadow. One light source, one elevation scale.
12. **Appeal**: motion personality matches the product.

## UX laws
13. **Fitts's law**: target time grows with distance and shrinks with size. Big primary targets, destructive ones far from common ones, screen edges count as infinite.
14. **Bigger hit areas**: extend beyond the glyph. 44x44pt touch, 40px dense desktop, 24px WCAG 2.2 minimum. No overlap.
15. **Hick's law**: decision time grows with choices. Reduce, group, disclose progressively, highlight a default.
16. **Miller's law**: about 7 plus or minus 2 items in working memory. Chunk what gets memorized (phone numbers, forms); do not use it to cap lists people scan.
17. **Doherty threshold**: under about 400ms feels instant. Feedback inside 100ms, skeletons or optimistic updates for longer.
18. **Postel's law**: accept liberally, send conservatively. Allow spaces and dashes in phone numbers, any email casing, paste into OTP fields; normalize on submit.
19. **Jakob's law**: users expect your product to work like the others they use. Reuse familiar patterns.
20. **Frequency of use**: the more often an action happens, the less animation and ceremony it gets. Frequent is instant and quiet; rare gets room for delight.

Worth pairing: proximity and common region, Von Restorff, peak-end rule, Tesler's law, Zeigarnik effect.

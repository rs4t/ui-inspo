# 20 ways to make beautiful animations

1. Ease-out for entrances.
2. Dropdowns 150-250ms.
3. Stagger list rows by about 30ms.
4. Scale to 0.97 on press (never below 0.95).
5. Stretch moving knobs about 12% along their travel (sliders, toggles, pills).
6. Stagger details as the animation settles; secondary elements arrive just after the main one.
7. Arcs for object movement: split X and Y easing so the path curves.
8. Pulse once to confirm success (one short scale or glow pulse, no loop).
9. Ease-in-out for moves of elements already on screen.
10. Start popovers at scale 0.95.
11. Enter from the trigger: transform-origin at the trigger.
12. Exit back to the trigger: reverse the path.
13. No bounce on everyday UI.
14. Do not tween while the user holds or drags. Track 1:1, animate on release.
15. Exits about 20% shorter than enters (enter 250ms, exit 200ms).
16. Overlap old and new states during a swap; do not wait for the old one to finish.
17. Use masks (`clip-path`) for reveals and color changes.
18. Crossfade icons with a little blur.
19. Rubber-band past bounds.
20. Reuse the same `layoutId` so shared elements animate between states instead of re-mounting.

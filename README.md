# Risk Profile Quiz · Rounded prototype

Interactive HTML prototype of the "Rounded · JioBlackRock" risk-profile quiz, dark intro (Figma v16 B · Dark) then light, full-width questions, full screen.

Opens with the Figma "Final animation · v16 B" intro (vertical-fade track · gold-ring pivot · dotted pointer · chip label); tap anywhere to skip to its end, then Start begins the questions.

Open `index.html` in a browser. Deep links: `#home` (intro already settled), `#q1`–`#q4`, `#result`.

Phones only: desktops, laptops and tablets see a "scan to open on your phone" QR screen. Add `?preview` to the URL to bypass it for demos. Phones held sideways are asked to turn upright.

The intro has a FULL SCREEN button. Android uses the browser's full screen mode and then explains how to exit; iPhone (no full screen API in Safari) shows Add to Home Screen steps plus how to exit. The result screen vibrates on Android; on iPhone (Safari 18+) a system haptic plays when the last answer is tapped. Icons are inlined in the page, so they never wait on the network.

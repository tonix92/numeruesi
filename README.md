# Numëruesi i monedhave · V4

**Count the euro coins in a WEDO coin counting tray from one photo, offline, on your phone.**
Numëron monedhat euro në numëruesin WEDO nga një foto e vetme, pa internet, direkt në telefon.

👉 **Hape / Open:** https://tonix92.github.io/numeruesi/

Falas, pa reklama, pa llogari, pa server. Fotot nuk largohen kurrë nga telefoni.

---

## 🇦🇱 Si përdoret
1. Hape faqen në telefon (mund ta shtosh në ekranin kryesor: menyja e shfletuesit → *Shto në ekranin kryesor*). Pas hapjes së parë punon edhe pa internet.
2. Bëj foto **drejt nga lart**, me **të gjithë pjesën e bardhë brenda** dhe pak hapësirë rreth saj, pa hije mbi monedha.
3. Faqja gjen vetë qoshet, numëron çdo kolonë dhe i ngjyros rreshtat:
   - 🟢 **e sigurt**: kolonë bosh, ose një lloj monedhe që korrigjimet e tua e kanë vërtetuar (≥3 korrigjime që e parashikojnë saktë njëra-tjetrën)
   - 🟡 **kontrollo**: u numërua, por ±1 monedhë është e mundshme; kontrolloje me sy
   - 🔴 **dështoi**: matja nuk u bë dot ose forma e numëruesit nuk përputhet
4. Korrigjo me prekje te kutitë (5 monedha secila) ose me − / +, pastaj shtyp **“Konfirmo numrat e saktë”**. Ky korrigjim ruhet vetëm në telefonin tënd dhe përdoret te numërimet e ardhshme.

## 🇬🇧 How the V3 algorithm works
1. **Tray corners (automatic):** low-saturation bright pixels (the white plastic) → largest region → the 4 straight edges are fitted with RANSAC + PCA and intersected. A shape check (aspect ratio 0.65 ± 6.5 %, no corner touching the image border) catches many cropped or wrong detections. Corners can always be dragged by hand.
2. **Homography:** the tray is straightened into a fixed 1100 × 1700 px image, so all 8 rows and every compartment have known positions.
3. **Coin band per row:** copper/gold by colour saturation; the silver 2 € rim by brightness plus fine edge texture, so plain shadows are rejected.
4. **Stack length:** the stack starts at the label and is followed column by column. Edges are taken at 50 % of the metal level (robust against blur).
5. **Gaps between coins:** a gap is skipped only if it is really empty (white tray) and followed by at least one more coin. The gap length is then subtracted. Larger gaps or metal further along the row give a warning instead of a guess.
6. **Count:** the compartment pitch is the tray's own ruler (each compartment holds exactly 5 coins): `count = 5 × length ÷ pitch − offset`. The offset per coin type accounts for the last coin leaning.
7. **Cross-check (experimental):** neighbouring compartments are offset up/down, so 5-coin groups show up as a “stair” pattern on the lower edge. The number of groups found must agree with the length count; if not, the row is flagged. This check is drawn on the image (blue = full groups, orange = last group), but on real photos it is only right about half the time, so it only gives warnings and never changes the number.
8. **Local calibration that actually learns:** every confirmed correction stores (in IndexedDB, on the phone) the raw length measurement, the detected count, the real count, corners and the offsets used. For each coin type the offset is re-estimated as a weighted mean of `raw − real` (prior weight 1). The next photo uses the new offset. A coin type turns green only when ≥3 corrections exist and each one is predicted exactly from the others (leave-one-out). Saving the photo is optional and off by default; **the calibration does not use the photo**, only the measurements.
9. **Row check:** the dark seams between the 8 rows are fitted to a template (scale + offset). If the last or first row comes out too short, the corners are wrong or the tray is cut, and every row turns red.
10. **Visualisation:** coloured box per stack, small white ticks per estimated coin, blue lines where each compartment should be, stair groups, red areas for detected gaps, and the reason for every warning under the row.

Plain JavaScript and Canvas, one HTML file, no libraries, no AI model, no server. OpenCV.js was considered and not used: it is about 8 MB to download, and the steps needed here (homography, thresholds, profiles) are small enough to write directly.

## Test results (V4)
Tested on 23 full-tray photos with hand-counted truth (184 columns), leave-one-photo-out, in Chrome: **134/184 columns exact (73%)**, 38 off by ±1, 12 off by 2–4. Old V3 on the same photos: 40/184. See `TESTS.md`.

## Limitations
- Only 2 photos with coins and known counts were available for testing. Low light, strong reflections, single coins, many angles and more photos are untested.
- A row check now compares the dark lines between the 8 rows with where they should be, and flags a tray cut off at the top or bottom. It is built from only 2 good photos.
- Errors go up and down between photos (photo scale), so one correction does not fix other photos automatically. The calibration helps when your own photos show the same error every time.
- Made for the 8-column WEDO euro tray.

## Privacy
Everything runs in the browser. No network requests after the page loads (no fonts or scripts from other sites). Corrections and optional photos are stored only in this browser's IndexedDB and can be deleted under “Kalibrimi im”.

## License
MIT

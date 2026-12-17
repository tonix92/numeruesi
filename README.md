# Numëruesi i monedhave

**Count the euro coins in a WEDO coin counting tray from one photo, offline, on your phone.**
Numëron monedhat euro në numëruesin WEDO nga një foto e vetme, pa internet, direkt në telefon.

👉 **Hape këtu / Open:** https://tonix92.github.io/numeruesi/

---

## 🇦🇱 Si përdoret
1. Hape faqen në telefon (mund ta shtosh edhe në ekranin kryesor: menyja e shfletuesit → *Shto në ekranin kryesor*).
2. Bëj një foto të numëruesit **drejt nga lart**, me **të gjithë pjesën e bardhë brenda** dhe pak hapësirë rreth saj.
3. Faqja gjen vetë qoshet, numëron çdo kolonë dhe tregon totalin dhe rolet.
4. Nëse ndonjë numër s'është i saktë, korrigjoje me prekje ose me − / +.

Falas, pa reklama, pa llogari. Fotoja nuk dërgohet askund: gjithçka llogaritet në telefon.

## 🇬🇧 How it works
- **Tray detection:** finds the white inserts, fits the four straight edges and intersects them to get the corners; the photo is then straightened with a perspective transform.
- **Coin detection:** per column, finds the band where metal is (copper/gold by colour, the silver 2 € rim by colour plus fine edge texture, so shadows are ignored) and measures how far the coin stack reaches.
- **Ruler from the tray itself:** every compartment holds exactly 5 coins, so the spacing of the compartment walls (measured with a frequency scan) is used as a ruler. This makes the count independent of where the corners are placed.
- **Count:** stack length ÷ (compartment spacing ÷ 5), with a per-denomination correction for the last leaning coin.

No AI model, no server, no internet needed. Plain JavaScript, one HTML file.

## Limitations
- Tested so far on a small set of photos; 1 c and 2 c columns are not tested yet.
- The whole tray must be in the photo. A tray cut off at the edge can give a wrong count.
- Made for the 8-column WEDO euro tray.

## Data
Coin dimensions: official euro coin specifications (diameter and thickness of each coin).

## License
MIT

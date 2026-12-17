# Testet e V4 (17.12.2026)

## Të dhënat
23 foto të plota të numëruesit, të bëra nga lart, me numrat e saktë të numëruar me dorë (184 kolona).
Ndryshimet: 1c (34, 24, 23), 2c (22, 18, 16, 14, 13), 10c (27, 23, 17), 20c (21, 18, 12), 50c (18, 15, 8), 1€ (9, 7, 4), 2€ (7, 4, 2).

## Metoda e vlerësimit (e ndershme)
Korrigjimi për çdo lloj monedhe mësohet nga fotot. Që rezultati të mos jetë "i fryrë", çdo foto testohet me korrigjimin e mësuar **vetëm nga 22 fotot e tjera** (leave-one-out). Gjithçka u ekzekutua në Chrome, me të njëjtin kod si faqja.

## Rezultatet
| Versioni | Kolona të sakta | Gabim gjithsej (monedha) | Foto me 8/8 të sakta |
|---|---|---|---|
| V3 (kodi i vjetër) | 40 / 184 (22%) | 229 | 0 / 23 |
| V3 + korrigjim i mësuar nga fotot | 111 / 184 (60%) | 95 | – |
| **V4** | **134 / 184 (73%)** | **67** | **9 / 23** |

Gabimet e V4: 0 → 134 kolona, ±1 → 38 kolona, ±2 → 8, ±3–4 → 4.

Sipas monedhës (të sakta nga 23): 1c 14, 2c 16, 5c 16, 10c 18, 20c 18, 50c 17, 1€ 16, 2€ 19.

Gabimi i totalit në euro për foto: 0 € (ose ±0,02 €) në 11 foto, ±0,11–0,64 € në 4 foto, 1–4,5 € në 8 foto (kryesisht nga 1 € ose 2 € me ±1–2 monedha).

## Foto jashtë të dhënave të trajnimit
- Fotoja jote e parë e vjetër (42,65 €): 6/8 kolona të sakta (10c +2, 2€ −2).
- Foto nga afër dhe anash (orig3): 1/8 – metoda nuk punon me foto me kënd.

## Çfarë ndryshoi nga V3
1. **Rafinimi i qosheve:** skajet majtas/djathtas të pjesës së bardhë gjenden me saktësi (kjo cakton shkallën përgjatë kolonave). Në provat paraprake: rreth +18 kolona të sakta.
2. **Korrigjim automatik lart/poshtë:** vijat mes 8 rreshtave krahasohen me vendin e pritur; nëse numëruesi del i prerë ose i zgjatur, qoshet zhvendosen vetë. Paralajmërimet e rreme ranë nga 10 foto në 1.
3. **1 € dhe 2 €:** fillimi i grumbullit matej keq (argjendi), prandaj tani matet vetëm fundi (fillimi i kanalit është fiks). 2€: nga 2 në 19 kolona të sakta.
4. **Korrigjimi për çdo monedhë** u mësua nga 23 fotot, jo nga 2.

## Çfarë nuk funksionoi (u provua dhe u hoq)
- Shkallë e veçantë për çdo rresht nga muret e ndarjeve: e bëri më keq (114 kundrejt 131).
- Model për monedhën e fundit që anon (sipas 1–5 monedhave në ndarje): pa përmirësim.
- Pjesa dhjetore e matjes si shenjë pasigurie: rreshtat "të sigurt" dhe "të pasigurt" kishin të njëjtën saktësi (73%), prandaj nuk përdoret. Prandaj çdo kolonë me monedha mbetet **e verdhë**.

## Kufizimet
- Saktësia deri në një monedhë **nuk është arritur**: rreth 1 në 4 kolona gabon me ±1.
- Testuar me një numërues, një telefon, një vend dhe dritë të ngjashme.
- Fotot nga afër/anash japin gabime të mëdha.
- Një monedhë e vetme që shtrihet në ndarjen e fundit mund të numërohet si 3–4.

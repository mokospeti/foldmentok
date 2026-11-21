# 🌍 FÖLDMENTŐK – Játékterv

*Közös családi fejlesztés · 0.1-es prototípus · 2026. november*

---

## Hogyan indul?

1. Dupla kattintás az **`index.html`** fájlra → megnyílik a böngészőben (Chrome vagy Edge).
2. Kell hozzá internet, mert a 3D-motor (Three.js) onnan töltődik le.
3. „Kezdjük!” → az egér „befogódik” a játékba. **Esc** = szünet.

Szerkesztéshez a legjobb a **VS Code** (ingyenes): bal oldalt a kód, a böngészőben pedig
**F5**-tel frissítve azonnal látszik a változás.

---

## 1. Az ötlet egy mondatban

> Egy kockákból épült, beteg Földön járunk 2087-ben: a szemetet újrahasznosítjuk, fákat
> ültetünk, zöld áramot termelünk, és ha már elég van, leállítjuk a füstölgő gyárakat –
> közben látjuk, ahogy a szürke világ újra zöld és kék lesz.

## 2. Történet

2087-et írunk. Három régi gyár ontja a füstöt, a fű elszürkült, a tavak megbarnultak,
mindenhol szemét hever. Te vagy a legfiatalabb **Földmentő**. Segítőd **Robi**, a kis
újrahasznosító robot, aki tanácsokat ad és örül minden sikerednek.

## 3. A játék fő körforgása

```
  Szemét kiütése ──► ♻ anyag ──► Barkácsolás (C) ──► Napelem / Szélturbina
        ▲                                                    │
        │                                                    ▼
  A világ gyógyul ◄── Gyár leállítása (+⚙) ◄──── Elég zöld áram ⚡?
        │
        └──► Fák ültetése, víztisztítók ──► még gyorsabb gyógyulás
```

**A fő tanulság, amit a játék „tanít”:** a gyárat nem lehet csak úgy kikapcsolni, mert a
városnak áram kell. Előbb meg kell építeni a tiszta energiát, és *utána* lehet leállítani a
szennyezőt. Ha pedig a szennyezés forrása megszűnik, **a természet magától is gyógyulni kezd**.

## 4. A Föld egészsége (0–100%)

Három rész átlaga, mindegyiknek saját csíkja van a bal felső sarokban:

| Rész | Mitől lesz jobb? |
|---|---|
| 💨 **Levegő** | kevesebb működő gyár, több felnőtt fa (20 fa a cél) |
| 🌱 **Talaj** | mérgezett fű helyett egészséges fű, eltakarított szemét és olaj |
| 💧 **Víz** | tiszta vízoszlopok aránya a koszosakhoz képest |

A világ **látványa is követi** az egészséget: szmogos barna ég → kék ég, szürke felhők →
fehér felhők, sűrű köd → messzire látni. 55% fölött **virágok** nyílnak.
**85%-nál nyersz**, utána tovább lehet építeni.

## 5. Kockák és tárgyak

| Kocka | Mit csinál? |
|---|---|
| 🗑️ Szemét | kiütve 1–2 ♻ újrahasznosított anyag |
| 🛢️ Olajfolt | kiütve eltűnik, javítja a talajt |
| 🏭 Gyárkemence | csak akkor üthető ki, ha van elég zöld áram; ad 3 ⚙ alkatrészt |
| 🌱 Csemete | 12 mp alatt fává nő, a fa meggyógyítja maga körül a füvet |
| ☀️ Napelem | +1 ⚡ |
| 🌬️ Szélturbina | +3 ⚡, forgó lapátokkal |
| 💧 Víztisztító | a környékén (7 kocka) megtisztítja a koszos vizet |
| 🍃 Lomb | 35% eséllyel csemetét ad |

**Áram:** a városnak 12 ⚡ kell. Egy gyár 4 ⚡-t ad, tehát egy gyár leállításához 4 ⚡ zöld
áramot kell előbb építeni.

**Receptek (C gomb):** Napelem = 3 ♻ · Szélturbina = 4 ♻ + 2 ⚙ · Víztisztító = 2 ♻ + 2 kő ·
2 Csemete = 1 farönk

## 6. Küldetések

1. Szedj össze 10 szemetet
2. Ültess el 3 csemetét
3. Építs 4 napelemet
4. Állíts le egy gyárat
5. Építs egy szélturbinát
6. Tisztíts meg 25 vízoszlopot
7. Állítsd le mind a 3 gyárat
8. Érd el a 85%-os Föld-egészséget

Ha 70 másodpercig nem történik semmi, Robi tippet ad az aktuális küldetéshez.

---

## 7. 👦 Közös fejlesztés – szintek a fiadnak

A kód elején van egy **🎨 GYEREKSAROK** rész, csupa magyar névvel és magyarázattal. Ott
minden úgy van megírva, hogy kódolás-tudás nélkül is lehessen benne „barkácsolni”.
Javasolt sorrend (minden szint egy-egy közös délután):

### 1. szint – Számok átírása ⭐
A `BEALLITASOK` részben:
- `gravitacio: 4` → holdbéli ugrálás 🌙
- `ugrasEreje: 15` → szuperugrás
- `faNovekedesiIdo: 2` → villámgyors fák
- `vilagMag: 1234` → teljesen új világ!
- `szemetSzama: 200` → szemétdomb-kihívás

### 2. szint – Szövegek és Robi ⭐⭐
- Robi mondatainak átírása (`ROBI`, és a küldetések `robi:` szövegei)
- A küldetések címeinek és jutalmainak átírása
- A nyitóképernyő történetének átírása (a fájl tetején, a HTML részben)

### 3. szint – Új recept ⭐⭐
A `RECEPTEK` listába egy új sor, például:
```js
{ mit:'tegla', db:4, kell:{ ko:2 }, leiras:'Kőből téglát égetünk.' },
```

### 4. szint – Kocka átfestése ⭐⭐⭐
A `CSEMPEK` részben a színek `[piros, zöld, kék]` számhármasok (0–255).
Pl. legyen lila a fű: `fu_teteje: ... [150,60,200] ...`

### 5. szint – Saját új kocka ⭐⭐⭐
Három helyre kell beírni:
1. `CSEMPEK` → megrajzolni (pl. `kristaly: (p,r) => { alap(p,r,[120,220,255],30); }`)
2. `BLOKK_LISTA` → **a lista VÉGÉRE** egy új sor: `{ kulcs:'kristaly', nev:'Kristály', tex:'kristaly', ad:'kristaly' }`
3. `TARGYAK` → `kristaly: { nev:'Kristály', blokk:'kristaly' }`, és a `GYORSSAV`-ba is be lehet tenni

### 6. szint – Új küldetés ⭐⭐⭐⭐
A `KULDETESEK` listába egy új elem, pl.: „Építs egy 10 kocka magas tornyot” vagy
„Ültess 20 fát” (`kesz:()=>stat.fakNottek>=20`).

---

## 8. Ötletláda – amit később meg lehet csinálni

Ezeket érdemes a fiaddal együtt rangsorolni („mi legyen a következő?”):

- 🐦 **Visszatérő állatok** – 60% felett madarak, nyuszik jelennek meg
- 🌧️ **Eső és napszakok** – éjszaka a napelem nem termel, a szélturbina igen (tanulságos!)
- 💾 **Mentés** – hogy holnap is folytatni lehessen
- 🗺️ **Térkép** (T gomb) – felülnézet a gyárakkal és a szennyezéssel
- 👾 **Szemétszörny** – szemétből összeálló lény, amit „újra kell hasznosítani”
- 🚲 **Közlekedés** – kerékpárút építése az autóutak helyett
- 🌊 **Óceán-takarítás** – műanyagszigetek a tengeren
- 🏙️ **Város** – épületek, amelyek kigyulladnak, ha van áram
- 🤖 **Robi fejlesztése** – Robi követ, és magától is szed fel szemetet
- 👥 **Két játékos** – ugyanazon a gépen, osztott képernyővel
- 🎵 **Zene** – saját dallam a győzelemhez

## 9. Technikai jegyzet (szülőknek)

- Egyetlen fájl: `index.html` – HTML + CSS + JavaScript, Three.js r128 (CDN-ről).
- A textúrák a kódban vannak megrajzolva (16×16 pixel), nincs külső képfájl.
- A világ 96×48×96 kocka, 16×16-os darabokra (chunk) bontva, csak a látható oldalak rajzolódnak ki.
- `index.html?teszt` – tesztmód egérbefogás nélkül; a böngésző konzoljában a `jatek.allapot`
  mutatja a belső állapotot.
- Mentés még nincs: az oldal frissítésekor a világ újraindul.

# Projektų sąrašas: kas yra portfolio, o ko nėra

Atnaujinta: 2026-12-09. Palyginta: visos GitHub saugyklos (`brutall100`) ir kortelės `index.html`.
Šis failas nepublikuojamas svetainėje (`docs/` yra `_config.yml` sąraše `exclude`).

## Iš viso

- GitHub saugyklų: **45**
- Portfolio kortelių: **37** (viršuje rodoma „36 Projects built“, nes pats portfolio nesiskaičiuoja)
- Ko nėra portfolio: **8** saugyklos (žr. žemiau). Dauguma jų yra šablonai, archyvai arba ne projektai.

## Demo su sugalvotais duomenimis (pridėta 2026-12-09)

Abu klientai dar neatsakė, todėl demo svetainėse vietoj tikrų duomenų rodomi sugalvoti.

| Kortelė | Saugykla | Demo nuoroda | Tikrasis klientas | Sugalvoti duomenys |
| --- | --- | --- | --- | --- |
| Signa | `piktograma` (vieša) | <https://piktograma.onrender.com> ⚠️ patikrinti, ar adresas teisingas | Piktograma, Jonava | „Signa“, Pavyzdžio g. 4, Kaunas, nuo 2008 m., +370 600 00003 / 00004, info@example.com |
| Rida | `ramuda` (privati, todėl be „Code“ mygtuko) | <https://ramuda.onrender.com> | Ramuda, Kėdainiai | „Rida“, Pavyzdžio g. 3, Panevėžys, +370 600 00001 / 00002, info@example.com |

Duomenys pakeisti šakoje `claude/fiktyvus-duomenys` abiejose saugyklose. Render svetainės pasikeis
tik tada, kai ta šaka bus sujungta į `main`.

**Kai klientas sutiks:** grąžinti tikrus duomenis (`src/brand.js` → `defaultName`, `src/seed.js` →
kontaktai) ir portfolio kortelėje pakeisti pavadinimą.
**Kai klientas nesutiks:** palikti kaip yra – tai jau sugalvotas prekės ženklas.

Pastaba: Render adresai (`piktograma.onrender.com`, `ramuda.onrender.com`) vis dar turi tikrą
pavadinimą. Juos pakeisti galima tik Render nustatymuose (naujas servisas arba savas domenas).

## Portfolio esantys projektai (37)

| # | Kortelė | Saugykla | Ženkliukas |
| --- | --- | --- | --- |
| 1 | Viktorina.live | greičiausiai `SFTP_Viktorina` (privati, todėl be „Code“ mygtuko) | Veikia |
| 2 | KD Legacy | `kdl-legacy` | Veikia |
| 3 | Nuoga Siela | `nuoga-siela` | Veikia |
| 4 | Vinica | `vinica-grape-shop` | Veikia |
| 5 | Pasitūsinam | `pasitusinam` (privati) | Veikia |
| 6 | Palydėk mane | `palydek-mane` (privati) | Veikia |
| 7 | **Signa** (nauja) | `piktograma` | Demo |
| 8 | **Rida** (nauja) | `ramuda` (privati) | Demo |
| 9 | Jonavos gidas (buvo „Visit Jonava“, dabar <https://jonava.eu>) | `scrimba-hometown-jonava` | Veikia |
| 10 | LAMP Login | `lamp-login-registration` | Demo |
| 11 | RegiLogi | `php-register-login-lt` | Demo |
| 12 | MOT Fashion Shop | `mot-fashion-shop` | Demo |
| 13 | WeekMenu | `weekmenu-ai-meal-planner` | Veikia |
| 14 | CNC operatorius | `cnc-operatorius` (privati) | Kuriama |
| 15 | Perfume Shop | `kvepalai-medusa` (privati) | Kuriama |
| 16 | Todo Notebook | `todo-notebook` | Demo |
| 17 | NASA Page | `nasa-page` | Demo |
| 18 | Team Movie Night | `team-movie-night` | Demo |
| 19 | Voting System | `voting-system` | Demo |
| 20 | PetPals | `petpals-express-mongodb` | Demo |
| 21 | Ember Chat | `ember-chat` | Demo |
| 22 | Dandelion Chat | `dandelion-chat` | Demo |
| 23 | JSONPlaceholder Archive | `jsonplaceholder-archive` | Demo |
| 24 | Viktorina v2 | `viktorina-v2` | Demo |
| 25 | Wayfare | `wayfare-travel-landing` | Demo |
| 26 | Jonas Jonaitis | `petras-dovydaitis` | Demo |
| 27 | Neon Odometer | `scrimba-react-counter` | Demo |
| 28 | Book Recommender | `openai-book-recommender` | Demo |
| 29 | Movie Pitch | `scrimba-ai-movie-pitch` | Demo |
| 30 | Modal Window Demo | `modal-window-demo` | Demo |
| 31 | Node Register & Login | `node-register-login` | Demo |
| 32 | Viktorina v1 | `viktorina-v1` | Demo |
| 33 | Awesome UI | `awsome-ui` | Demo |
| 34 | Birthday Gift Card | `scrimba-birthday-gift` | Demo |
| 35 | Extra Dice | `scrimba-extra-dice-game` | Demo |
| 36 | Personal Site | `scrimba-personal-site` | Demo |
| 37 | Personal Portfolio | `aldas-portfolio` | – |

## Saugyklos, kurių portfolio nėra (8)

| Saugykla | Matomumas | Kodėl nėra / ką daryti |
| --- | --- | --- |
| `business-site-node-starter` | privati | Šablonas, iš kurio padaryti KD Legacy, Signa ir Rida. Galima paminėti kaip atskirą projektą. |
| `claude-skills-template` | vieša | Šablonas Claude įgūdžiams. Galima pridėti, jei nori parodyti darbą su AI įrankiais. |
| `svetaine-sablonas` | privati | Svetainės šablonas. Reikia nuspręsti. |
| `paslaugos-taisykles` | privati | Paslaugų taisyklės (tekstas, ne programa). Greičiausiai nereikia. |
| `TradeServer` | privati | Nežinoma, ar baigta. Reikia nuspręsti. |
| `SFTP2_Viktorina` | privati, archyvuota | Senesnė Viktorinos versija – jau yra Viktorina.live kortelė. |
| `Aldas_CAO` | vieša, archyvuota | Senas projektas. Greičiausiai nereikia. |
| `brutall100` | vieša | GitHub profilio aprašymas, ne projektas. |

Tikrai trūkstami kandidatai: `business-site-node-starter`, `claude-skills-template`,
`svetaine-sablonas`, `TradeServer`.

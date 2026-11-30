# CHROMASYNC 2026 – Webová prezentace festivalu VR filmů

> **Semestrální práce z předmětu Web Design (5. semestr)**  
> Česká zemědělská univerzita v Praze
> PEF · Katedra informačních technologií
> Garant předmětu: doc. Ing. Pavel Šimek, Ph.D.  
> Autor: Rafael Prokop 
> Téma: Fiktivní festival

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)
![Responzivita](https://img.shields.io/badge/responzivita-mobil_/_tablet_/_desktop-7928CA)
![Licence](https://img.shields.io/badge/licence-MIT-blue)

---

## O projektu

**CHROMASYNC VR FILM FESTIVAL 2026** je fiktivní mezinárodní festival virtuální reality, 360° stereoskopické kinematografie a prostorových zážitků. Jeho čtvrtý ročník se koná 23.–25. října 2026 na Výstavišti Praha v Křižíkových pavilonech.

Cílem semestrální práce je navrhnout a zprovoznit **kompletní webovou prezentaci festivalu** – od představení programu a tvůrců přes praktické informace až po personalizaci návštěvy. Web funguje jako informační uzel i jako hravá digitální ochutnávka imerzivního zážitku.

Řešení je postavené na **čistém HTML, CSS a JavaScriptu bez frameworku a bez build nástrojů**. Data jsou načítána z jediného JSON souboru, takže web není závislý na žádném backendu. Návštěvník si může sestavit vlastní program, ukládat rezervace a procházet obsah na mobilu, tabletu i desktopu.

Web se skládá z pěti samostatných stránek:

| Stránka | Účel |
| :--- | :--- |
| **Úvod** (`index.html`) | Hero sekce s odpočtem, 3D headset, festivalové metriky, kurátorský výběr, scény, O festivalu, FOV simulátor, ceník, trailer a newsletter |
| **Program** (`program.html`) | Harmonogram 60 položek ve třech dnech, filtry (den, scéna, technologie, věk), fulltext a přepínání mřížky / časové osy |
| **Tvůrci** (`tvurci.html`) | Katalog 60 tvůrců a studií s filtry, detailem a propojením na program |
| **Praktické info** (`prakticke-info.html`) | Interaktivní mapa areálu, doprava, bezbariérovost, hygiena, FAQ, press kit a kontaktní formulář |
| **Vstupenky** (`vstupenky.html`) | Čtyři typy pasů, rodinný pas, živá rekapitulace objednávky a demo checkout s kódem |

---

## 🚀 Jak web spustit

Web nevyžaduje instalaci, build ani balíčkovací nástroje.

### 1. Přímé otevření v prohlížeči

Otevřete soubor [`projekt/web/index.html`](projekt/web/index.html) dvojklikem nebo příkazem:

```bash
# macOS
open projekt/web/index.html

# Linux
xdg-open projekt/web/index.html
```

Web se načte i přes protokol `file:///`. V tomto režimu se data použijí z vložené zálohy `FESTIVAL_DATA` přímo v `app.js`.

### 2. Lokální HTTP server (doporučeno)

Server zajistí načítání `projekt/data.json` a věrnější chování prohlížeče:

```bash
cd projekt/web
python3 -m http.server 8000
```

Poté otevřete **[http://localhost:8000/](http://localhost:8000/)**.

### 3. Co je potřeba

- Libovolný moderní prohlížeč (Chrome, Firefox, Safari, Edge).
- **Žádné závislosti** – neinstalujte npm balíčky.
- Fonty **Outfit**, **Plus Jakarta Sans** a **JetBrains Mono** se načítají z Google Fonts. Při výpadku sítě se použije systémový fallback a web zůstane plně funkční.

---

## 📁 Struktura projektu

```text
.
├── README.md
├── LICENSE
└── projekt/
    ├── data.json                   # datová základna festivalu
    ├── project-specification.md    # specifikace, IA, scénáře, vizuální koncept
    ├── progress-02.md              # zpráva o postupu – prototyp
    ├── progress-03.md              # zpráva o postupu – finální web
    ├── progress-04.md              # zpráva o postupu – review-ready verze
    ├── prototyp/                   # archivovaný interaktivní prototyp
    │   ├── index.html
    │   ├── style.css
    │   └── app.js
    └── web/                        # finální webová prezentace
        ├── index.html
        ├── program.html
        ├── tvurci.html
        ├── prakticke-info.html
        ├── vstupenky.html
        ├── style.css
        ├── app.js
        └── assets/
            ├── chromasync-teaser.mp4
            └── chromasync-teaser-poster.jpg
```

**Klíčové soubory:**

- **`projekt/web/`** – finální řešení. Všech pět stránek sdílí `style.css` a `app.js`.
- **`projekt/data.json`** – jediný zdroj dat. Web ho načítá přes `fetch('../data.json')`; při běhu z disku se použije vložená záloha.
- **`projekt/web/assets/`** – lokální motion teaser a poster; web funguje i offline.
- **`projekt/prototyp/`** – původní jednostránkový prototyp. Je zachovaný bez zásahů jako podklad pro porovnání.
- **`project-specification.md`** – informační architektura, cílové skupiny, uživatelské scénáře a datový model.

---

## 🧭 Co si v aplikaci vyzkoušet

### 1. Program, filtry a časová osa

1. Otevřete [`program.html`](projekt/web/program.html).
2. Přepínejte mezi dny (Vše / Pátek / Sobota / Neděle).
3. Zvolte scénu, technologii a věkovou kategorii v rozbalovacích filtrech.
4. Do vyhledávání napište část názvu, popisu nebo jména tvůrce – výsledky se filtrují okamžitě a ignorují diakritiku.
5. Přepněte zobrazení mezi **kartovou mřížkou** a **chronologickou časovou osou**.
6. Vyzkoušejte předfiltrovaný odkaz, například `program.html?stage=stage-matrix-6dof&tech=haptic`.

### 2. Můj rozvrh, kolize a export

1. U libovolné položky klikněte na **„Přidat do rozvrhu“**.
2. V horní liště sledujte odznak s počtem uložených položek.
3. Otevřete výsuvný panel **Můj rozvrh** a zkontrolujte řazení podle času.
4. Přidejte dvě položky, které se překrývají – systém na kolizi upozorní.
5. Rozvrh se ukládá do `localStorage` (`chromasync_schedule`) a zůstává i po zavření prohlížeče a po přechodu mezi stránkami.
6. V panelu použijte **📅 iCal** (export do kalendáře), **🔗 Sdílet** (odkaz `program.html?schedule=...`) nebo **🖨️ Tisk / PDF**.

### 3. Rezervace slotu

1. Otevřete detail položky, která rezervaci vyžaduje.
2. Vyberte preferované VR zařízení a potvrďte rezervaci jménem a e-mailem.
3. Systém vygeneruje kód ve formátu `RES-XXXXXX`, zobrazí zařízení a uloží rezervaci do `localStorage` (`chromasync_reservations`).
4. **Poznámka:** rezervace je pouze simulovaná, neodesílá se na žádný server.

### 4. Katalog tvůrců

1. Otevřete [`tvurci.html`](projekt/web/tvurci.html).
2. Filtrujte podle role nebo vyhledávejte podle jména, země a tagu (bez ohledu na diakritiku).
3. Klikněte na kartu tvůrce – otevře se detail s biografií, tagy a propojenými vystoupeními.
4. Z detailu lze položku přímo přidat do vlastního rozvrhu.
5. Karty se skládají do 1, 2, nebo 3 sloupců podle šířky okna.

### 5. Vstupenky a checkout

1. Otevřete [`vstupenky.html`](projekt/web/vstupenky.html).
2. Vyberte 1-denní, rodinný, 3-denní nebo VIP pas; u denních pasů zvolte termín a počet.
3. Sledujte živou rekapitulaci vpravo – mění se pass, termín, počet, merch i celková cena.
4. Odešlete formulář a získáte demo kód `ORD-2026-XXXXXX` s potvrzením ke stažení.
5. Zkuste předvolený odkaz `vstupenky.html?pass=family&day=3`.

### 6. 3D Lab, mapa a praktické informace

1. Na úvodní stránce klikněte na **🧩 Rozložit komponenty** u headsetu (exploded view).
2. Ve **FOV simulátoru** přepínejte 6DOF / 3DOF / ambientní režim a spusťte haptický i binaurální audio test.
3. Otevřete [`prakticke-info.html`](projekt/web/prakticke-info.html) a klikněte na pavilon v **interaktivní mapě** areálu.
4. Rozbalte FAQ (prvky `<details>`), stáhněte **press kit** a vyzkoušejte kontaktní formulář.
5. Odeslání kontaktního formuláře zobrazí potvrzovací notifikaci – **zpráva se nikam neodesílá**, jde o ukázku interakce.

### 7. Responzivita a ovládání klávesnicí

- Na mobilu (320–414 px) se v hlavičce objeví hamburger menu s výsuvnou navigací.
- Na tabletu (640–1023 px) se karty skládají do dvou sloupců, na desktopu (1024 px a více) do tří.
- Odkaz **„Přeskočit na obsah“** se zobrazí po stisku `Tab`.
- Modální okna zavřete klávesou `Esc`.
- Viditelný `:focus-visible` stav usnadňuje orientaci při ovládání klávesnicí.
- V nastavení systému lze zapnout omezení animací (`prefers-reduced-motion`).
- Na úvodní stránce je lokální **motion teaser** (MP4) a newsletter s demo uložením.

---

## 🛠 Technologie a přístupy

| Oblast | Řešení |
| :--- | :--- |
| **Značkovací jazyk** | Sémantické HTML5 – `header`, `nav`, `main`, `section`, `article`, `footer`, `<dialog>`, `<details>` |
| **Stylování** | CSS3 – vlastní proměnné (design tokens), Grid a Flexbox, `clamp()` pro fluidní typografii, glassmorphism (`backdrop-filter`), `@media print` |
| **JavaScript** | Vanilla JS (ES6+), bez frameworku a bez externích knihoven |
| **Data** | `projekt/data.json` načítaný přes `fetch`, s vloženou zálohou `FESTIVAL_DATA` pro `file://` |
| **Perzistence** | `localStorage` – osobní rozvrh, rezervace, demo objednávky a newsletter |
| **Média** | Lokální MP4 motion teaser + poster v `web/assets/` (bez externího videa) |
| **Typografie** | Outfit (nadpisy), Plus Jakarta Sans (text), JetBrains Mono (technická metadata) |
| **Build** | Žádný – web běží přímo v prohlížeči |
| **Backend** | Žádný – veškerá logika běží na klientovi |

**Proč bez frameworku:** Zadání kladlo důraz na čistý kód, rychlý start a běh bez instalace. Vanilla JS umožňuje web otevřít přímo z disku a zároveň ukázat práci se stavem, DOM a `localStorage` bez skrytých závislostí.

---

## 📊 Datová základna

Data jsou normalizovaná a referenčně integrovaná. Všechny vazby jsou jednoznačné a v datech nejsou sirotčí záznamy.

| Entita | Počet | Popis |
| :--- | :---: | :--- |
| **`festival`** | 1 | Metadata festivalu, termín, lokalita, motto a statistiky |
| **`stages`** | 4 | Dome Alpha, Matrix Arena, Neon Stage, Oasis Hub – technické zázemí a kapacita |
| **`performers`** | 60 | Režiséři, 3D vývojáři, VR studia a lektoři z 32 zemí |
| **`program_items`** | 60 | Projekce, 6DOF zážitky, workshopy a masterclasses – 20 položek na každý den |

**Kontrola dat:**

- Každá programová položka odkazuje na existující scénu (`stage_id`) a na 1–4 existující tvůrce (`performer_ids`).
- Každý z 60 tvůrců vystupuje alespoň v jedné položce.
- Časy jsou rozprostřené od 09:30 do 23:00 bez kolizí na stejné scéně.
- Délka položky odpovídá rozdílu `start_time` a `end_time`.

---

## ♿ Přístupnost a testování

**Přístupnost (směřováno k WCAG 2.2 AA):**

- Sémantická struktura stránky a logické pořadí nadpisů.
- Skip-link pro přeskočení navigace.
- Výrazný `:focus-visible` stav s `outline-offset: 3px`.
- `aria-current="page"` u aktivní položky navigace.
- Modální dialogy zavíratelné klávesou `Esc`.
- Interaktivní cíle o velikosti alespoň 44 × 44 px.
- Respektování `prefers-reduced-motion`.
- Tisková šablona `@media print` pro čistý výstup na A4.

**Provedené kontroly:**

- Ruční testování na šířkách 320, 360, 390, 414, 768, 1024, 1280 a 1440 px.
- Ověření integrity interních odkazů a kotev mezi všemi pěti stránkami.
- Syntaxová kontrola JavaScriptu (`node --check projekt/web/app.js`).
- Funkční ověření filtrů, vyhledávání bez diakritiky, časové osy, kolizí v rozvrhu, rezervací, iCal exportu, sdíleného odkazu, checkoutu i ukládání do `localStorage`.
- Automatizovaný prohlížecí audit (Chromium/Playwright) – 52 scénářových kontrol, bez chyb v konzoli.
- Automatizovaný audit přístupnosti (axe-core, WCAG 2.1 AA + best-practice) – 0 závažných nálezů na všech pěti stránkách při 390, 1024 a 1440 px.
- Ověření běhu přes `file:///` i přes lokální HTTP server.

Podrobný popis testů a jejich výsledků je v [`projekt/progress-04.md`](projekt/progress-04.md).

---

## ⚠️ Známé limity

- Web je **pouze frontend** – nemá backend, databázi, reálnou platbu ani přihlášení.
- Kontaktní formulář, rezervace, newsletter a checkout jsou **simulované**; data se nikam neodesílají a zůstávají v `localStorage`.
- Festival, tvůrci i program jsou **fiktivní ukázková data** vytvořená pro účely semestrální práce.
- Přesná typografie závisí na dostupnosti Google Fonts; při offline režimu se použije systémový fallback.
- Jazykový přepínač **CZ / EN** není implementován; web je plně v češtině, protože překlad 60 anotací a biografií by vyžadoval samostatnou jazykovou datovou sadu.
- Motion teaser je **grafický title card**, nikoli skutečný sestřih filmů; veškerá média jsou lokální a bez licenčních nároků.
- Týmové avatary jsou záměrně stylizované (emoji + barevný gradient), nikoli reálné fotografie.
- Projekt neobsahuje veřejně commitnutou testovací sadu závislou na Playwrightu; testovací skript byl použit při vývoji a jeho výsledky jsou zdokumentované v `progress-04.md`.

---

## 📄 Licence a autor

- **Licence:** MIT – podrobnosti v souboru [LICENSE](LICENSE).
- **Autor:** Rafael Prokop
- **Škola:** Česká zemědělská univerzita v Praze, Provozně ekonomická fakulta
- **Předmět:** Web Design (5. semestr)

---

*Vytvořeno v rámci studia na Provozně ekonomické fakultě ČZU v Praze.*
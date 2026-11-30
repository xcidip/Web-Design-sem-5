# Zpráva o postupu: Review-ready verze webu CHROMASYNC 2026

**Projekt:** CHROMASYNC VR FILM FESTIVAL 2026  
**Předmět:** Web Design (5. semestr) – závěrečné odevzdání  
**Autor:** Rafael Prokop  
**Datum:** 30. 11. 2026  
**Výstup:** [`projekt/web/`](web/) – pět stránek, spustitelných přímo z disku i přes HTTP

---

## 1. Aktuální stav

Web je ve stavu, který považuji za **review-ready**: obsahuje všechny hlavní části z projektové specifikace, projde všemi třemi uživatelskými scénáři, funguje na mobilu i desktopu a nemá známé blokující chyby.

### 1.1 Struktura a obsah

| Část | Soubor | Stav |
| :--- | :--- | :--- |
| Úvodní stránka | `index.html` | Hero s odpočtem, 3D headset, metriky, kurátorský výběr, scény, O festivalu, FOV simulátor, ceník, teaser, newsletter |
| Program | `program.html` | 60 položek, 3 dny, filtry den/scéna/technologie/věk, fulltext bez diakritiky, mřížka + časová osa |
| Tvůrci | `tvurci.html` | 60 tvůrců a studií, filtry rolí, hledání, detail s biografií a vazbou na program |
| Praktické info | `prakticke-info.html` | Interaktivní mapa pavilonů, doprava, hygiena, kinetóza, bezbariérovost, FAQ, press kit, kontakt |
| Vstupenky | `vstupenky.html` | 4 typy pasů včetně rodinného, živá rekapitulace, demo checkout s kódem objednávky |
| Můj rozvrh | sdílený drawer | Ukládání položek, detekce kolizí, iCal export, sdílený odkaz, tisk/PDF |

### 1.2 Datová základna

- `data.json`: 1 festival, 4 scény, 60 tvůrců, 60 programových položek (20 na každý den).
- Všechny vazby jsou referenčně integritní, žádný tvůrce není sirotčí, časy odpovídají délkám a na stejné scéně nejsou kolize.
- Data jsou synchronizovaná s vloženou zálohou `FESTIVAL_DATA` v `app.js`, takže web funguje i přes `file:///`.

### 1.3 Interaktivita

- Filtrování programu v reálném čase, rychlé štítky, přepínač mřížka/časová osa.
- Detail položky s tvůrci, hardwarem, věkem, kapacitou a rezervací.
- Výběr preferovaného VR zařízení při rezervaci a vygenerování kódu `RES-XXXXXX`.
- Osobní rozvrh s detekcí překryvů, exportem do iCal, sdílením odkazu a tiskem.
- Vyhledávání tvůrců a programových položek bez ohledu na diakritiku.
- Interaktivní mapa areálu s propojením na detail pavilonu.
- 3D exploded view headsetu, FOV simulátor 6DOF/3DOF/ambient, haptický test a Web Audio spatial audio ukázka.
- Checkout vstupenek s živým součtem, rodinným pasem a potvrzením objednávky.
- Newsletter, kontaktní formulář a press kit (všechny demo akce jsou jasně označené).

---

## 2. Co se změnilo proti verzi z `progress-03.md`

1. **Nová stránka Vstupenky** (`vstupenky.html`) s kompletním demo nákupem a rekapitulací. Dřívější ceník pouze odkazoval do programu a neumožňoval dokončit objednávku.
2. **Rodinný denní pas** (1 990 Kč) doplněn na úvodní stránku, do praktických informací i do checkoutu. Scénář 3 tak lze dokončit nákupem rodinné vstupenky.
3. **Věkový filtr programu** byl doplněn vedle scény a technologie. Scénář 3 již nevyžaduje pouze rychlý štítek „Rodina & Děti“.
4. **FAQ doplněno o otázku na dioptrické brýle** a odpověď o distančních vložkách a IPD. Scénář 3 tak prochází přesně podle specifikace.
5. **Interaktivní mapa areálu** v praktických informacích – klikací pavilony s zvýrazněním detailu a toastem.
6. **Exploded view headsetu** a **Web Audio spatial audio demo** v 3D Labu.
7. **Export rozvrhu do iCal** a **sdílený odkaz** `program.html?schedule=...`; import rozvrhu z odkazu se uloží do `localStorage`.
8. **Newsletter** a sekce **O festivalu** na úvodní stránce.
9. **Lokální motion teaser** (MP4 + poster) místo dřívějšího tlačítka, které pouze zobrazilo toast.
10. **Opravy dat a scénářů:**
    - `prog-27` (Kybernetický únik) nyní obsahuje haptickou vestu bHaptics, takže filtr „Matrix Arena + Haptika“ opravdu vrací očekávanou položku.
    - `prog-41` (Rodinné nedělní dopoledne) končí v 10:00, takže nekoliduje se Symbiózou lesních hub v 10:00. Scénář 3 může uložit obě projekce.
    - Opravena překlepová chyba „bBHaptics“ v popisu Matrix Areny.
11. **Přístupnost:** doplněny skryté nadpisy `h2` pro seznamy, opraveny `aria-label` u tlačítek (shoda s viditelným textem), odstraněn konfliktní label u showreelu. Audit axe-core je nyní bez nálezů.
12. **Odpočet:** po skončení festivalu se již nezobrazuje „Festival právě probíhá“, ale stav „4. ročník proběhl“.
13. **Robustnost:** bezpečné načítání `localStorage`, ošetření poškozených dat, fallback při chybějícím `data.json`, žádné console chyby při `file://`.

---

## 3. Ověření uživatelských scénářů

### Scénář 1 – Gamer hledá 6DOF zážitek s haptikou

1. Otevřete `program.html`.
2. Klikněte na **Den 2 (Sobota 24. 10.)**.
3. V filtru scény zvolte **Matrix Arena** a v technologii **Haptická vesta & dotek**.
4. Výsledkem je *Kybernetický únik: Úniková místnost s časovou smyčkou* (12:00–12:45).
5. Otevřete **Detail & Slot**, přidejte položku do rozvrhu a vyberte zařízení (např. HTC Vive Focus 3).
6. Zadejte jméno a e-mail, potvrďte rezervaci.

**Ověřeno:** položka se uloží do rozvrhu, zobrazí se kód `RES-XXXXXX`, zařízení a pokyn dorazit 10 minut předem.

### Scénář 2 – Filmová studentka hledá Matea Silvu

1. Otevřete `tvurci.html`.
2. Do hledání napište `Mateo Silva`.
3. Otevřete profil – zobrazí se biografie, tagy a všechna vystoupení.
4. U páteční projekce *Hlasy tajícího ledu: Arktická expedice* (11:15–11:55) klikněte na **+ Přidat**.
5. Otevřete **Můj rozvrh** a zkontrolujte časovou osu.

**Ověřeno:** profil zobrazuje 4 akce (páteční film, páteční soutěžní blok, nedělní Doteky války a nedělní retrospektivu). To je více než dva příklady ve specifikaci, ale jde o konzistentní data; páteční film končí v 11:55, takže masterclass v 12:00 nekoliduje.

### Scénář 3 – Rodič s dětmi

1. Otevřete `program.html`, zvolte **Den 3 (Neděle 25. 10.)** a filtr **Rodiny & děti (do 12 let)**.
2. V seznamu jsou *Rodinné nedělní dopoledne: Ptačí let nad Amazonií* (09:30–10:00) a *Symbióza lesních hub: Cesta podhoubím* (10:00–10:45).
3. Přidejte obě položky do rozvrhu – systém nehlásí kolizi.
4. V `prakticke-info.html` otevřete FAQ:
   - *Od kolika let je festival vhodný pro děti?*
   - *Mohu mít ve VR brýlích dioptrické brýle?*
5. Přejděte na `vstupenky.html?pass=family&day=3`, zvolte počet a dokončete demo objednávku.

**Ověřeno:** obě projekce lze uložit, FAQ odpovídá na obavy rodiče a rodinný pas lze koupit s rekapitulací a kódem `ORD-2026-XXXXXX`.

---

## 4. Co a jak bylo testováno

### 4.1 Statické kontroly

| Kontrola | Nástroj | Výsledek |
| :--- | :--- | :--- |
| Syntaxe JavaScriptu | `node --check projekt/web/app.js` | bez chyb |
| Interní odkazy a kotvy | vlastní Node skript nad všemi 5 HTML | 0 chybějících cílů |
| Duplicitní `id` | vlastní Node skript | 0 duplicit |
| Integrita dat | Node skript: scény, tvůrci, délky, kolize, sirotci | 0 chyb |
| Synchronizace JSON ↔ embedded data | porovnání parsovaných objektů | shodné |

### 4.2 Prohlížecí testy

Použil jsem Chromium přes Playwright (vývojová závislost mimo produkční web) a lokální HTTP server. Testovací sada měla **52 kontrol**, všechny prošly:

- načtení všech pěti stránek a počet dynamicky vykreslených karet (4 featured, 4 scény, 60 programových položek, 60 tvůrců);
- scénář 1 včetně filtru, detailu, přidání do rozvrhu, rezervace a kódu;
- scénář 2 včetně hledání Matea Silvy, detailu a přidání akce;
- scénář 3 včetně věkového filtru, obou rodinných projekcí, FAQ a mapy;
- checkout: předvyplnění z URL, změna počtu, součet, objednávka a kód;
- iCal export (soubor `.ics`), sdílený odkaz a import rozvrhu;
- detekce kolizí u dvou překrývajících se položek;
- chování položek bez povinné rezervace (skrytý formulář + vysvětlující poznámka);
- běh přes `file:///` u všech pěti stránek s vloženou datovou zálohou;
- žádné chyby v konzoli při HTTP ani při `file://`;
- žádné horizontální přetečení na šířkách **320, 360, 390, 414, 768, 1024, 1280 a 1440 px**.

### 4.3 Přístupnost

- Automatizovaný audit **axe-core** (WCAG 2.1 A/AA + best-practice) na všech pěti stránkách při šířkách 390, 1024 a 1440 px: **0 nálezů**.
- Otevřený dialog detailu: **0 nálezů**.
- Ručně ověřeno: skip-link, `:focus-visible`, `aria-current`, zavírání dialogů klávesou `Esc`, ovladatelnost hamburger menu, kontrastní témata, respektování `prefers-reduced-motion`.
- Opravené nálezy z auditu:
  - `aria-label` u tlačítka rozvrhu neobsahoval viditelný text a počet položek;
  - `aria-label` u přepínačů mřížka/časová osa neobsahoval viditelný text;
  - tlačítka „Přidat do rozvrhu“ měla příliš obecný label;
  - v seznamu programu a tvůrců chyběl nadpis `h2` (přeskok z `h1` na `h3`).

### 4.4 Co testy neprokazují

- Nejde o zátěžový test ani test na reálných VR zařízeních.
- Platby, rezervace, newsletter a kontaktní formulář jsou simulace; neověřuje se doručení e-mailu ani platební brána.
- Automatizované testy nejsou součástí produkčního webu (web zůstává bez závislostí); jsou popsané zde pro reprodukci.

---

## 5. Použití AI a ověření AI výstupů

AI jsem použil jako asistenta při implementaci, testování a psaní dokumentace. Následující výstupy byly ověřeny lidskou kontrolou i automatizovanými testy:

1. **Návrh chybějících částí (checkout, mapa, newsletter, FAQ).**
   - *Přínos:* rychlé kostry HTML/CSS a návrh textů.
   - *Ověření:* každá nová sekce byla proklikána v prohlížeči, zkontrolována na mobilu a prošla axe auditem.

2. **Datové a scénářové chyby.**
   - AI test odhalil, že filtr „Matrix Arena + Haptika“ nevrací *Kybernetický únik*, protože v datech chyběla haptická vesta. Opraveno v `data.json` i v embedded kopii.
   - AI návrh původně nechal rodinné projekce překrývat se; po ověření scénáře byl změněn konec první projekce na 10:00 a přepočítána délka.
   - *Ověření:* znovu spuštěn scénář 3 a kontrola integrity dat.

3. **Přístupnost.**
   - *Nedostatky AI:* generované `aria-label` neodpovídaly viditelnému textu, v seznamech chyběl `h2`.
   - *Ověření:* axe-core našel konkrétní uzly; opravy byly provedeny ručně a audit zopakován do nulového stavu.

4. **Časovač a stav festivalu.**
   - Původní AI logika zobrazovala po skončení festivalu „Festival právě probíhá“.
   - Opraveno na tři stavy: odpočet před festivalem, „probíhá“ během festivalu, „proběhl“ po něm; ověřeno simulovaným datem.

5. **Vyhledávání.**
   - Původní AI implementace používala `toLowerCase().includes()`, takže „kyberneticky“ bez diakritiky nic nenašlo.
   - Doplněna normalizace `NFD` a odstranění diakritiky; ověřeno testem.

6. **Texty a dokumentace.**
   - AI navrhlo strukturu `progress-04.md`, README a marketingové texty. Všechny věcné údaje (počty, data, ceny, jména) byly porovnány s `data.json` a specifikací.
   - Odstraněny nepravdivé sliby (např. dřívější tvrzení o „4K spatial audio traileru“ nahrazeno skutečným lokálním teaserem bez zvuku).

7. **Testovací skript.**
   - Playwright scénář vznikl s asistencí AI, ale byl spuštěn proti reálnému prohlížeči a všechny výsledky jsou v této zprávě. Testovací závislosti nejsou součástí odevzdávaného webu.

**Zásada:** AI nebyla použita jako zdroj pravdy. Každý výstup musel projít buď datovou validací, prohlížecím testem, axe auditem, nebo ruční kontrolou.

---

## 6. Známé nedostatky (neblokující)

| Nedostatek | Dopad | Poznámka |
| :--- | :--- | :--- |
| Chybí přepínač CZ / EN | Nižší shoda s původní navigační specifikací | Web je plně český; překlad 60 anotací by vyžadoval druhý jazykový dataset. |
| Platba a rezervace jsou simulované | Nelze reálně koupit vstupenku | Záměr semestrálního projektu; data zůstávají v `localStorage`. |
| Teaser je grafický title card, ne filmový sestřih | Nižší marketingový efekt | Lokální MP4 bez licenčních nároků, funguje offline. |
| 3D headset je CSS/Canvas, ne Three.js | Jiná technologie než příklad ve specifikaci | Interakce (rotace, exploded view) je funkční a bez externích závislostí. |
| Avatary tvůrců jsou emoji | Méně realistický katalog | Záměrně stylizované, konzistentní a bez licenčních fotek. |
| Press kit je pouze textový | Chybí high-res fotografie | Obsahuje fakta, statistiky, scény a kontakty. |
| Bez backendu a reálného e-mailu | Žádná skutečná perzistence mezi zařízeními | Sdílení rozvrhu řeší odkaz s parametrem `schedule`. |

Žádný z těchto bodů nebrání projití scénářů 1–3 ani základnímu review.

---

## 7. Spuštění a rychlá kontrola

```bash
# 1) Otevření přímo z disku
xdg-open projekt/web/index.html

# 2) Doporučený HTTP server
cd projekt/web
python3 -m http.server 8000
# http://localhost:8000/
```

Rychlé kontroly pro recenzenta:

1. `index.html` → hero, odpočet/ukončení, 3D headset, O festivalu, teaser, newsletter.
2. `program.html` → 60 položek, den 2 + Matrix Arena + Haptika → Kybernetický únik → detail → rezervace.
3. `tvurci.html` → hledání `Mateo Silva` → profil → přidání páteční projekce.
4. `program.html` → den 3 + Rodiny & děti → obě rodinné projekce → rozvrh bez kolize.
5. `prakticke-info.html` → mapa, FAQ o dioptrických brýlích, press kit.
6. `vstupenky.html?pass=family&day=3` → rekapitulace → objednávka → kód.
7. Mobil 360 px → hamburger menu, spodní akce, žádné horizontální přetečení.

---

## 8. Závěr

Review-ready verze splňuje všechny tři scénáře, má kompletní obsah i data, funkční interaktivitu, responzivní layout a čistý audit přístupnosti. Zbývající nedostatky jsou vědomé, neblokující a popsané výše; žádný z nich nebrání nezávislému zhodnocení projektu.
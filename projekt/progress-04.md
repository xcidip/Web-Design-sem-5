# Zpráva o postupu – Vstupenky, osobní rozvrh a dokončení webu

**Projekt:** CHROMASYNC VR FILM FESTIVAL 2026\
**Předmět:** Web Design (5. semestr) – závěrečné odevzdání\
**Období:** 13.–30. listopadu 2026\
**Výstupní složka webu:** [`projekt/web/`](web/) (spustitelné přímo v prohlížeči i přes lokální HTTP server)

---

## 1. Aktuální stav

Web má pět stránek a používá HTML, CSS a JavaScript. Festivalový program i katalog tvůrců jsou dostupné také při spuštění přímo z disku.

1. **Vstupenky (`vstupenky.html`)** – Pátá stránka webu nabízí čtyři typy festivalových pasů včetně rodinného denního pasu za 1 990 Kč. Typ pasu a den lze předvyplnit odkazem z jiné stránky. Rekapitulace reaguje na volbu pasu a počtu vstupenek a po odeslání demo objednávky zobrazí potvrzovací kód.
2. **Program a tvůrci (`program.html`, `tvurci.html`)** – Katalog 60 programových položek má nový věkový filtr a přepracované karty s výraznějším časem, scénou a samostatnými akcemi pro detail a rozvrh. Hledání v obou katalozích podporuje dotazy bez diakritiky a filtr rolí tvůrců sjednocuje velikost písmen. U rezervací vybraných projekcí lze zvolit preferované VR zařízení.
3. **Můj rozvrh** – Výsuvný panel umožňuje otevřít detail uložené projekce, zkontrolovat časové kolize, stáhnout kalendářový soubor `.ics`, zkopírovat sdílený odkaz nebo vytisknout výběr. Při procházení přes `file:///` se výběr předává mezi stránkami v parametru `localSchedule`, včetně prázdného výběru po vymazání.
4. **Úvodní stránka (`index.html`)** – Přibyly sekce O festivalu a newsletter, lokální teaser (MP4 a náhledový obrázek), rozložený pohled na headset a ukázka prostorového zvuku přes Web Audio. Odpočet rozlišuje období před festivalem, jeho průběh a ukončení.
5. **Praktické informace (`prakticke-info.html`)** – Výstaviště je znázorněno schematickým plánem čtyř pavilonů s krytým bezbariérovým koridorem. Návštěvnické informace doplňuje FAQ o dioptrických brýlích, press kit a odkaz na rodinný pas.

---

## 2. Aktuální best practices v oblasti UX a designu

| Oblast | Uplatněný princip | Konkrétní implementace na webu |
| :--- | :--- | :--- |
| **Vizuální hierarchie** | **Přehledné skenování karet** | Čas a scéna jsou viditelné v horní části programové karty. Detail a přidání do rozvrhu mají vlastní tlačítka. |
| **Filtrování** | **Vyhledávání podle potřeb návštěvníka** | Věkové doporučení funguje vedle dne, scény a technologie. Dotaz lze zadat bez české diakritiky. |
| **Nákup** | **Průběžná zpětná vazba** | Checkout průběžně přepočítává cenu a shrnuje zvolený pas, den a počet vstupenek před potvrzením. |
| **Přístupnost** | **Sémantika a ovládání klávesnicí** | Seznamy mají vlastní nadpisy, popisky vybraných tlačítek odpovídají viditelnému textu a animace respektují `prefers-reduced-motion`. |
| **Osobní plánování** | **Přenosný rozvrh** | Soubor iCal lze otevřít v kalendáři, odkaz předá výběr projekcí a tisk využívá vlastní rozložení. |
| **Offline běh** | **Vložená datová záloha** | Web používá `FESTIVAL_DATA` při otevření z disku nebo při nedostupnosti souboru `data.json`. Teaser je uložený přímo v projektu. |

---

## 3. Co se proti předchozí verzi změnilo a proč

1. **Dokumentace a licence** – Doplnil jsem README s popisem webu a návodem ke spuštění a přidal licenci MIT.
2. **Role tvůrců** – Hodnoty rolí se při filtrování porovnávají bez ohledu na velikost písmen. Záznamy se stejnou rolí se tak zobrazují společně i při rozdílném zápisu v datech.
3. **Programové karty a navigace** – Nové rozložení odděluje metadata, anotaci a akce. V hlavičce jsem upravil rozestupy navigačních položek.
4. **Dokončení návštěvnických scénářů** – Přibyly vstupenky, věkový filtr, export rozvrhu a rozšířené informace pro návštěvníky. V datech dostal *Kybernetický únik* haptickou vestu bHaptics, aby se zobrazil při kombinaci filtrů Matrix Arena a Haptika. *Rodinné nedělní dopoledne* nově končí v 10:00, kdy začíná *Symbióza lesních hub*. Obě položky lze přidat do rozvrhu bez časové kolize.
5. **Přenos rozvrhu z lokálních stránek** – Prohlížeč může při otevření z disku oddělit úložiště jednotlivých HTML stránek. Navigace proto přenáší aktuální výběr mezi lokálními stránkami. Současně byl v popisu Matrix Areny opraven překlep v názvu bHaptics.
6. **Plán areálu a panel rozvrhu** – Klikací mapu jsem přepracoval na schéma pavilonů. V panelu rozvrhu jsem změnil rozložení a přidal možnost otevřít detail uložené projekce.
7. **Odolnější práce se stavem** – Při načítání uložených dat se kontroluje jejich očekávaný typ, import sdíleného rozvrhu filtruje neznámé identifikátory a odstraňuje duplicity. Hodnoty vkládané do HTML šablon procházejí escapováním. Při změně rozvrhu se aktualizují příslušná tlačítka v katalogu i v kurátorském výběru.

---

## 4. Známé nedostatky

- **Demo formuláře** – Objednávka vstupenek, rezervace projekcí, newsletter a kontaktní formulář simulují odeslání. Platby, doručování e-mailů a skutečná rezervace kapacity by vyžadovaly serverovou část.
- **Jazyková verze** – Web je dostupný v češtině. Anglické rozhraní a překlady anotací zatím chybí.
- **Rozvrh mezi zařízeními** – Výběr je uložený v prohlížeči. Na jiné zařízení se přenáší ručně pomocí sdíleného odkazu nebo souboru `.ics`.

---

## 5. Co jsme testovali a jak

1. **Syntaktická kontrola** – Syntaxi finálního JavaScriptu jsem zkontroloval příkazem `node --check projekt/web/app.js`.
2. **Prohlížecí testy** – Při dokončování vstupenek jsem spustil 52 kontrol v Chromiu přes Playwright. Web jsem během nich otevřel přes lokální HTTP server i přímo z disku. Zahrnovaly všech pět stránek, filtrování a rezervaci projekce s haptikou, vyhledání Matea Silvy, rodinný program, demo objednávku, export a import rozvrhu i spuštění přes `file:///`. Kontrola horizontálního přetečení pokrývala šířky 320 až 1440 px.
3. **Přístupnost** – Ve stejné verzi jsem spustil axe-core na všech pěti stránkách a v otevřeném detailu projekce. Audit po opravách nehlásil žádné nálezy. Pozdější úpravy rozvrhu a plánu areálu jsem pro tuto zprávu zkontroloval v kódu.


### Průchod uživatelskými scénáři

- **Hráč hledající 6DOF s haptikou** – V sobotním programu vybere Matrix Arenu a haptickou vestu. Z výsledku otevře detail *Kybernetického úniku*, přidá projekci do rozvrhu a při demo rezervaci zvolí zařízení. Potvrzení zobrazí kód ve formátu `RES-XXXXXX`.
- **Studentka hledající konkrétního tvůrce** – V katalogu vyhledá Matea Silvu, otevře jeho profil a přidá páteční projekci přímo ze seznamu jeho vystoupení. Uloženou položku pak najde v panelu Můj rozvrh.
- **Rodina plánující návštěvu** – V nedělním programu použije věkový filtr a uloží dvě navazující projekce. V praktických informacích najde údaje k dioptrickým brýlím a plán areálu. Přes odkaz `vstupenky.html?pass=family&day=3` otevře rodinný pas s předvyplněným dnem a dokončí ukázkovou objednávku.

---

## 6. Použití AI a ověření AI výstupů

AI jsem využil při návrhu objednávkového formuláře, přípravě textů a návrhu testů. Výsledky jsem ověřil při průchodu webem v prohlížeči.

1. **Přístupnost** – Audit odhalil nesoulad mezi viditelným textem některých tlačítek a jejich atributem `aria-label` i chybějící nadpisy seznamů. Po úpravě popisků a nadpisů jsem audit spustil znovu.
2. **Vyhledávání a časovač** – Při testování jsem zkusil hledat bez diakritiky a otevřít úvodní stránku po skončení festivalu. Podle výsledků jsem upravil vyhledávání a doplnil stav „4. ročník proběhl“.

---

## 7. Spuštění webové prezentace

- **Přímé spuštění z disku** – Otevřete [`projekt/web/index.html`](web/index.html) v prohlížeči.
- **Lokální HTTP server** – Z kořene repozitáře spusťte `python3 -m http.server 8000` a otevřete `http://localhost:8000/projekt/web/`.

# Moved to other repo

# Obsah
- [Obsah](#obsah)
- [Funkční požadavky](#funk%c4%8dn%c3%ad-po%c5%beadavky)
  - [FP-001 Metronom](#fp-001-metronom)
  - [FP-002 Akordy](#fp-002-akordy)
  - [FP-003 Strumming pattern](#fp-003-strumming-pattern)
    - [FP-003-1 Vyhledávání](#fp-003-1-vyhled%c3%a1v%c3%a1n%c3%ad)
    - [FP-003-2 Zobrazení](#fp-003-2-zobrazen%c3%ad)
  - [FP-004 Přechytávání akordů](#fp-004-p%c5%99echyt%c3%a1v%c3%a1n%c3%ad-akord%c5%af)
    - [FP-004-1 Vlastní](#fp-004-1-vlastn%c3%ad)
    - [FP-004-2 Dle písně](#fp-004-2-dle-p%c3%adsn%c4%9b)
  - [FP-005 Písně](#fp-005-p%c3%adsn%c4%9b)
    - [FP-005-1 Vyhledávání](#fp-005-1-vyhled%c3%a1v%c3%a1n%c3%ad)
    - [FP-005-2 Zobrazení](#fp-005-2-zobrazen%c3%ad)
  - [*FP-006 Registrace*](#fp-006-registrace)
  - [FP-101 Přihlášení](#fp-101-p%c5%99ihl%c3%a1%c5%a1en%c3%ad)
  - [FP-102 Odhlášení](#fp-102-odhl%c3%a1%c5%a1en%c3%ad)
  - [FP-103 *Nastavení ladění*](#fp-103-nastaven%c3%ad-lad%c4%9bn%c3%ad)
  - [FP-201 Vytvoření písně](#fp-201-vytvo%c5%99en%c3%ad-p%c3%adsn%c4%9b)
  - [FP-202 Úprava písně](#fp-202-%c3%9aprava-p%c3%adsn%c4%9b)
- [Nefunkční požadavky](#nefunk%c4%8dn%c3%ad-po%c5%beadavky)
  - [NP-001 Webová aplikace](#np-001-webov%c3%a1-aplikace)
  - [NP-002 API](#np-002-api)

# Funkční požadavky

## FP-001 Metronom
Aplikace zobrazí uživateli metronom. Uživatel má možnost si zvolit rychlost, postupné zrychlování a zapnout či vypnout metronom.

## FP-002 Akordy
Aplikace zobrazí uživateli akordy, uživatel má možnost nastavit si naladění vlastních strun, *uložit toto nastavení*, přepínat mezi přednastavenými laděním (sopránové, baritonové...) a vybrat si nějakou podmnožinu akordů, která bude zobrazena.

## FP-003 Strumming pattern
### FP-003-1 Vyhledávání
Aplikace zobrazí uživateli katalog strumming patternů, uživatel má možnost řadit dle počtu výskytů v písních.

### FP-003-2 Zobrazení
Aplikace zobrazí uživateli strumming pattern a metronom. Uživatel může ovládat metronom dle **FP-001** a zobrazení strumming patternu reaguje na nastavení rychlosti metronomu.

## FP-004 Přechytávání akordů
### FP-004-1 Vlastní
Aplikace umožní uživateli si vytvořit vlastní seznam akordů, s volbou nastavení metronomu dle **FP-001**, akordů dle **FP-002** a případně strumming patternu dle **FP-003-2**. Zobrazení strumming paternu má možnost vypnout. 
*Přihlášený uživatel má možnost si dané nastavení uložit pod libovolným jménem.*

### FP-004-2 Dle písně
Aplikace zobrazí uživateli přechytávání akordů dle **FP-004-1** s přednastavenými parametry podle vybrané písně.

## FP-005 Písně
### FP-005-1 Vyhledávání
Aplikace zobrazí uživateli katalog písní, uživatel může filtrovat dle obtížnosti, jména, autora, nebo použitých akordů.
*Přihlášený uživatel může filtrovat ještě podle oblíbených.*

### FP-005-2 Zobrazení
Aplikace zobrazí uživateli text písně, akordy a strumming pattern dle **FP-003-2**. Uživatel má možnost prokliku na přechytávání akordů dle **FP-004-2** a případně odkaz na přehrání písně na serveru třetí strany (např. youtube, spotify).

## *FP-006 Registrace*
*Aplikace vytvoří nový učet uživatele.*

## FP-101 Přihlášení
Aplikace přihlásí uživatele s údaji od uživatele.

## FP-102 Odhlášení
Aplikace odhlásí uživatele.

## FP-103 *Nastavení ladění*
*Aplikace nastaví ladění ukulele uživatele podle vstupu od uživatele*

## FP-201 Vytvoření písně
Aplikace umožňuje uživateli vytvořit nový záznam o písni.

## FP-202 Úprava písně
Aplikace umožňuje uživateli upravit existující záznam o písni.

# Nefunkční požadavky
## NP-001 Webová aplikace
Aplikace bude dostupná přes webové rozhraní. Webové rozhraní bude poskytovat podporu pro prohlížeče Mozilla Firefox a Google Chrome a to verze staré maximálně roku. Aplikace bude responzivní, tedy se bude adaptovat na velikost displaye uživatele a podporovat dané prohlížeče na mobilních telefonech. Dále bude SEO-friendly, tedy splňovat všechny náležitosti pro vyhledávače.

## NP-002 API
Aplikace bude vystavovat soukromé API a to ve formátu GraphQL a REST.
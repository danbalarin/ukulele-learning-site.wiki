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
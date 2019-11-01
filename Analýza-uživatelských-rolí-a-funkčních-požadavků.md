# Funkční požadavky

## FP-001 Metronom
Aplikace zobrazí uživateli metronom. Uživatel má možnost si zvolit rychlost, postupné zrychlování a zapnout či vypnout metronom.

## FP-002 Akordy
Aplikace zobrazí uživateli akordy, uživatel má možnost nastavit si naladění vlastních strun, *uložit toto nastavení,* vybrat si nějakou podmnožinu která bude zobrazena a přepínat mezi přednastavenými laděním (sopránové, baritonové...).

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
Aplikace zobrazí uživateli píseň, s textem, akordy, strumming patternem dle **FP-003-2**. Uživatel má možnost prokliku na přechytávání akordů dle **FP-004-2**.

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

## FP-201 Úprava písně
Aplikace umožňuje uživateli upravit exitující záznam o písni.

# Uživatelské role

## Uživatel
Běžný uživatel který se chce naučit hrát na ukulele nebo využít jinou funkcionalitu aplikace. Může použít metronom, učit se přechytávat akordy, akordy nebo celou písničku.
*Možnost se registrovat*

## *Přihlášený uživatel*
*To samé jako uživatel, plus možnost se přihlásit, ukládat oblíbené písničky, přechytávání akordů. Dále má možnost si nastaveit ladění vlastního ukulele, na což aplikace reaguje tak, že všude kde budou zobrazeny akordy, jmenovitě FP-002, FP-004-1, FP-004-2, tak má možnost přepnout mezi vlastním nastavením a výchozím.*

## Administrátor
To samé jako přihlášený uživatel, plus možnost editovat písničky (akordy, strumming pattern, odkaz na ukázku).

# Uživatelské role

## Uživatel
Běžný uživatel, který se chce naučit hrát na ukulele nebo využít jinou funkcionalitu aplikace. Může použít metronom, učit se akordy, jejich přechytávání a nebo celou písničku.
*Možnost se registrovat*

## *Přihlášený uživatel*
*To samé jako uživatel, plus možnost se přihlásit, ukládat oblíbené písničky, vlastní přechytávání akordů. Dále má možnost si nastavit ladění vlastního ukulele, na což aplikace reaguje tak, že všude kde budou zobrazeny akordy, jmenovitě FP-002, FP-004-1, FP-004-2, tak má možnost přepnout mezi vlastním nastavením a výchozím.*

## Moderátor
To samé jako přihlášený uživatel, plus možnost editovat písničky (akordy, strumming pattern, odkaz na ukázku).

# Případy užití (Use cases)

## UC-01: Ovládání metronomu
Případ užití umožňuje uživateli nastavovat parametry metronomu a ovládat ho. Mezi parametry patří tempo a způsob ukazování tempa (zvuková signalizace, blikání, odpočet, nebo vybrace na telefonu).
### HS: Zapnutí metronomu
1. Scénař začne když uživatel klikne na tlačítko "Start"
2. Aplikace spustí metronom s nastavenými parametry.
 - Aplikace reaguje na změny parametrů okamžitě.
3. Tlačitko "Start" se změní na tlačítko "Stop" a scénář končí.

### AS01: Vypnutí metronomu
1. Scénař začne když uživatel klikne na tlačítko "Stop"
2. Aplikace vypne metronom.
3. Tlačitko "Stop" se změní na tlačítko "Start" a scénář končí.

## UC-02: Výběru akordů
Případ užití umožní uživateli vyhledávat akordy, přepínat mezi přednastavenými laděními ukulele (sopranové, baritonové) nebo si nastavit svoje vlastní. *Pokud je uživatel přihlášen, pak má možnost si toto nastavení uložit jako svoje výchozí.*

### HS: Vyhledání akordu
1. Scénář začne, když uživatel klikne do vyhledávacího pole nebo vyhledávací pole získá focus.
2. Aplikace reaguje na vstup uživatele tak, že po každé změně hodnoty vyfiltruje akordy podle **Alg.1**

### AS01: Přepnutí ladění podle přednastavené hodnoty
1. Scénář začne po výběru z nabídky přednastavených hodnot.
2. Aplikace nastaví toto ladění jako aktualní ladění a scénář končí.

### Alg.1
1. Pokud text začíná znakem z množiny ["a", "b", "c", "d", "e", "f", "g"] pak filtruje výsledky podle daného znaku.
2. Pokud text obsahuje podřetězec "maj", pak vrátí pouze Major akordy.
3. Pokud text obsahuje podřetězec "min", pak vrátí pouze Minor akordy.
4. Pokud text obsahuje jeden z podřetězců ["dom", "7"], pak vrátí pouze Dominant akordy.
5. Vrátí vyfiltrované výsledky.


## UC-03 Výuka strumming patternů
 
## UC-04

## UC-05: Vyhledávání
Případ užití umožní uživateli vyhledávat akordy, strumming patterny a písně dle jejich jména nebo autora.

### HS: Vyhledávání
1. Scénář začne, když uživatel klikne do vyhledávacího pole nebo vyhledávací pole získá focus.
2. Aplikace zobrazí uživateli našeptávač, který bude rozdělen na 3 části:
   1. Část s akordy
     - Zobrazuje výsledky podle **Alg.1**
     - Bude zobrazovat maximálně 3 nejlepší výsledky
   2. Část se strumming patterny
     - Zobrazuje výsledky podle **Alg.2**
     - Bude zobrazovat maximálně 3 nejlepší výsledky
   3. Část s písněmi
     - Zobrazuje výsledky podle **Alg.3**
     - Bude zobrazovat maximálně 5 nejlepších výsledků
3. Pokud uživatel klikne na položku v našeptávači, tak bude přesměrován na příslušnou adresu a scénář končí.
4. Pokud uživatel klikne mimo našeptávač a nebo vyhledávací pole ztratí focus, pak se našeptávač skryje a scénář končí.
5. Pokud uživatel potvrdí vyhledávání (např. zmáčknutím tlačítka *enter*), pak je uživatel přesměrován na stránku vyhledávání a scénář končí.

### Alg.1
### Alg.2
### Alg.3


## UC-06: Správa písně
Případ užití umožňuje moderátorovi vytvořit novou píseň, případně upravit již existující.
### HS: vytvoření
### AS01: editace
### Alg: validace

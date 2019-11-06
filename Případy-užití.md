# Obsah
- [Obsah](#obsah)
- [Uživatelské role](#u%c5%beivatelsk%c3%a9-role)
  - [Uživatel](#u%c5%beivatel)
  - [*Přihlášený uživatel*](#p%c5%99ihl%c3%a1%c5%a1en%c3%bd-u%c5%beivatel)
  - [Moderátor](#moder%c3%a1tor)
- [Případy užití (Use cases)](#p%c5%99%c3%adpady-u%c5%beit%c3%ad-use-cases)
  - [UC-01: Metronom](#uc-01-metronom)
    - [HS: Zobrazení metronomu](#hs-zobrazen%c3%ad-metronomu)
    - [AS01: Zapnutí metronomu](#as01-zapnut%c3%ad-metronomu)
    - [AS02: Vypnutí metronomu](#as02-vypnut%c3%ad-metronomu)
  - [UC-02: Výuka akordů](#uc-02-v%c3%bduka-akord%c5%af)
    - [HS: Zobrazení akordů](#hs-zobrazen%c3%ad-akord%c5%af)
    - [AS01: Vyhledání akordu](#as01-vyhled%c3%a1n%c3%ad-akordu)
    - [AS02: Přepnutí ladění podle přednastavené hodnoty](#as02-p%c5%99epnut%c3%ad-lad%c4%9bn%c3%ad-podle-p%c5%99ednastaven%c3%a9-hodnoty)
    - [Alg.1](#alg1)
  - [UC-03 Výuka strumming patternů](#uc-03-v%c3%bduka-strumming-pattern%c5%af)
    - [HS: Zobrazení výuky strumming patternů](#hs-zobrazen%c3%ad-v%c3%bduky-strumming-pattern%c5%af)
    - [AS01: Výběr strumming patternu](#as01-v%c3%bdb%c4%9br-strumming-patternu)
    - [AS02: Synchronizace a zvýraňování](#as02-synchronizace-a-zv%c3%bdra%c5%88ov%c3%a1n%c3%ad)
  - [UC-04 Výuka písní](#uc-04-v%c3%bduka-p%c3%adsn%c3%ad)
    - [HS: Zobrazení stránky písně](#hs-zobrazen%c3%ad-str%c3%a1nky-p%c3%adsn%c4%9b)
    - [AS01: Zapnutí automatického odsouvání](#as01-zapnut%c3%ad-automatick%c3%a9ho-odsouv%c3%a1n%c3%ad)
    - [AS02: Vypnutí automatického odsouvání](#as02-vypnut%c3%ad-automatick%c3%a9ho-odsouv%c3%a1n%c3%ad)
  - [UC-05 Vyhledávání](#uc-05-vyhled%c3%a1v%c3%a1n%c3%ad)
    - [HS: Vyhledávání](#hs-vyhled%c3%a1v%c3%a1n%c3%ad)
    - [Alg.1](#alg1-1)
    - [Alg.2](#alg2)
    - [Alg.3](#alg3)
  - [UC-06: Správa písně](#uc-06-spr%c3%a1va-p%c3%adsn%c4%9b)
    - [HS: Zobrazení podrobností](#hs-zobrazen%c3%ad-podrobnost%c3%ad)
    - [AS01: Vytvoření](#as01-vytvo%c5%99en%c3%ad)
    - [AS02: Editace](#as02-editace)
    - [Alg: Validace](#alg-validace)

# Uživatelské role

## Uživatel
Běžný uživatel, který se chce naučit hrát na ukulele nebo využít jinou funkcionalitu aplikace. Může použít metronom, učit se akordy, jejich přechytávání a nebo celou písničku.
*Možnost se registrovat*

## *Přihlášený uživatel*
*To samé jako uživatel, plus možnost se přihlásit, ukládat oblíbené písničky, vlastní přechytávání akordů. Dále má možnost si nastavit ladění vlastního ukulele, na což aplikace reaguje tak, že všude kde budou zobrazeny akordy, jmenovitě FP-002, FP-004-1, FP-004-2, tak má možnost přepnout mezi vlastním nastavením a výchozím.*

## Moderátor
To samé jako přihlášený uživatel, plus možnost editovat písničky (akordy, strumming pattern, odkaz na ukázku).

# Případy užití (Use cases)

## UC-01: Metronom
Případ užití umožňuje uživateli nastavovat parametry metronomu a ovládat ho. Mezi parametry patří tempo a způsob ukazování tempa (zvuková signalizace, blikání, odpočet, nebo vybrace na telefonu).

**Parametry**:
Název parametru   |Typ                                      |Validace     
------------------|-----------------------------------------|-------------
Tempo             |Number                                   |0<tempo<300  
Způsob zobrazení  |"sound","countdown","visual","vibration" |jakákoliv kombinace

**Výstupy**:
Název výstupu     |Typ            |Popis
------------------|---------------|---------------
Tick Stream       |Stream\<bool\> |Stream do kterého je vyslána hodnota true s každým úderem metronomu

### HS: Zobrazení metronomu
1. Scénář začne když uživatel zobrazí tuto komponentu.
2. Aplikace zobrazí metronom a k němu příslušející nastavení

### AS01: Zapnutí metronomu
1. Scénař začne když uživatel klikne na tlačítko "Start"
2. Aplikace spustí metronom s nastavenými parametry.
 - Aplikace reaguje na změny parametrů okamžitě.
3. Tlačitko "Start" se změní na tlačítko "Stop" a scénář končí.

### AS02: Vypnutí metronomu
1. Scénař začne když uživatel klikne na tlačítko "Stop"
2. Aplikace vypne metronom.
3. Tlačitko "Stop" se změní na tlačítko "Start" a scénář končí.

## UC-02: Výuka akordů
Případ užití umožní uživateli vyhledávat akordy, vybírat zobrazenou podmnožinu, přepínat mezi přednastavenými laděními ukulele (sopranové, baritonové) nebo si nastavit svoje vlastní. *Pokud je uživatel přihlášen, pak má možnost si toto nastavení uložit jako svoje výchozí.*

**Parametry**:
Název parametru   |Typ     |Validace     
------------------|--------|--------
Vybrané akordy    |Chord[] |X
Aktualní ladění   |Tone[4] |X

**Výstupy**:
Název výstupu     |Typ            |Popis
------------------|---------------|---------------


### HS: Zobrazení akordů
1. Scénář začne po přechodu na stránku s akordy.
2. Aplikace zobrazí uživateli vyhledávací pole, které se řídí dle **AS01**
3. Aplikace zobrazí uživateli komponentu nastavování ladění, která se řídí dle **AS02**

### AS01: Vyhledání akordu
1. Scénář začne, když uživatel klikne do vyhledávacího pole nebo vyhledávací pole získá focus.
2. Aplikace reaguje na vstup uživatele tak, že po každé změně hodnoty vyfiltruje akordy podle **Alg.1**

### AS02: Přepnutí ladění podle přednastavené hodnoty
1. Scénář začne po výběru z nabídky přednastavených hodnot.
2. Aplikace nastaví toto ladění jako aktualní ladění a scénář končí.

### Alg.1
1. Pokud text začíná znakem z množiny ["a", "b", "c", "d", "e", "f", "g"] pak filtruje výsledky podle daného znaku.
2. Pokud text obsahuje podřetězec "maj", pak vrátí pouze Major akordy.
3. Pokud text obsahuje podřetězec "min", pak vrátí pouze Minor akordy.
4. Pokud text obsahuje jeden z podřetězců ["dom", "7"], pak vrátí pouze Dominant akordy.
5. Vrátí vyfiltrované výsledky.


## UC-03 Výuka strumming patternů
Případ užití umožní uživateli zobrazit uživateli stránku s výukou strumming patternů.

**Parametry**:
Název parametru   |Typ              |Validace     
------------------|-----------------|--------
Vybraný pattern   |StrummingPattern |X

**Výstupy**:
Název výstupu     |Typ            |Popis
------------------|---------------|---------------


### HS: Zobrazení výuky strumming patternů
1. Scénář začne po přechodu na stránku s výukou strumming patternů.
2. Aplikace zobrazí uživateli stránku s výukou strumming patternů.
3. Aplikace zobrazí uživateli komponentu z **UC-01**.
  - Pokud dojde k zapnutí/vypnutí metronomu, pak se spouští **AS02**
5. Aplikace zobrazí uživateli komponentu z **UC-02**.

### AS01: Výběr strumming patternu
1. Scénář začne když uživatel klikne na dropdown seznamu strumming patternů
2. Po výběru z dropdownu aplikace aktualizuje aktivní strumming pattern
3. Jestliže uživatel nepotvrdí výběr, pak aplikace nedělá nic, scénář končí
 
### AS02: Synchronizace a zvýraňování
1. Pokud došlo k vypnutí metronomu, pak aplikace přestane zvýrazňovat a scénář končí
2. Jinak aplikace začne zvýrazňovat směr hraní v synchronizaci s metronomem pomocí výstupu **Tick stream**.

## UC-04 Výuka písní
Případ užití umožní uživateli zobrazovat písně s texty, akordy, metronomem a doporučeným strumming patternem.

**Parametry**:
Název parametru   |Typ   |Validace     
------------------|------|--------
Vybraná píseň     |Song  |X
Rychlost odsouvání|Number|0<=speed<10

**Výstupy**:
Název výstupu     |Typ            |Popis
------------------|---------------|---------------


### HS: Zobrazení stránky písně
1. Scénář začne po přechodu na stránku písničky.
2. Aplikace zobrazí komponentu z **UC-03**
  - Nastaví strumming pattern, akordy a tempo dle písničky a znemožní editaci těchto paramterů.
3. Aplikace zobrazí text písně a ovládání automatického odsouvání

### AS01: Zapnutí automatického odsouvání
1. Scénař začne když uživatel klikne na tlačítko "Start".
2. Aplikace spustí automatické odsouvání s nastaveným parametrem.
 - Aplikace reaguje na změny parametru okamžitě.
3. Tlačitko "Start" se změní na tlačítko "Stop" a scénář končí.

### AS02: Vypnutí automatického odsouvání
1. Scénář začne když  uživatel klikne na tlačítko "Stop".
2. Aplikace vypne automatické odsouvání.
3. Tlačítko "Stop" se změní na "Start"

## UC-05 Vyhledávání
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
Viz. **UC-01 Alg.1**
### Alg.2
1. Vrátí strumming patterny k písním vyhledaným pomocí **Alg.3** ve stejném pořadí

### Alg.3
1. Vrátí nejlepší výsledky na základě shody textu s jmény písní a jejích autorů


## UC-06: Správa písně
Případ užití umožňuje moderátorovi vytvořit novou píseň, případně upravit již existující.
### HS: Zobrazení podrobností
### AS01: Vytvoření
1. Aplikace zobrazí formulář pro vyplnění vstupních dat.
2. Jakmile moderátor potvrdí formulář, aplikace validuje data na základě **Alg.1**.
3. Pokud selže validace, pak je uživatel zobrazena chybová hláška a scénář končí.
4. Aplikace uloží data.
   
### AS02: Editace
1. Aplikace zobrazí formulář pro vyplnění vstupních dat s předvyplněnými hodnotami podle editované písně.
2. Jakmile moderátor potvrdí formulář, pak:
   1. Pokud jsou data nezměněna, pak scénář končí.
   2. Jinak Aplikace validuje data na základě **Alg.1**.
3. Pokud selže validace, pak je uživatel zobrazena chybová hláška a scénář končí.
4. Aplikace uloží data.
### Alg: Validace

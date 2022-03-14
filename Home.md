# Obsah

[[_TOC_]]

# 1. Členové týmu

* Kirill Dumnov (dumk00)
* Václav Jochim (jocv00)
* Jiří Matějka (matj27)
* Dmitrii Nikolaev (nikd01)
* Viktor Vašek (vasv08)

# 2. Zadaní úlohy
Všichni známe jistě případ, kdy chceme vyrazit na výlet. Doma se oblečeme, připravíme si věci, vyrazíme a když za hodinu přijedeme na místo, zjistíme, že jsme se nevhodně oblékli. Naštěstí toto už se nám nikdy nestane díky této aplikaci. Aplikace totiž bude dle informací o počasí predikovat vhodný oděv.

Uživatel aplikace si bude moct aplikaci personalizovat dle jeho preferencí počasí. Bude si moct upravit jeho teplotní limity (tedy např. teplotu, při které mu už obvykle bývá zima, či naopak příliš teplo). Dále si bude moci v aplikaci zvolit lokalitu, do které se chystá (toto bude realizováno “klikací” mapou ČR). Samozřejmě si bude moct do aplikace přidat i informace o svém šatníku. Na základě těchto uživatelem poskytnutých informací aplikace vráti uživateli doporučení na vhodný oděv.

# 3. Seznam úkolů a jejich přiřazení členům týmu
- **Zadání úlohy:**
  - Jiří Matějka (matj27)

- **Založení wiki:**
  - Dmitrii Nikolaev (nikd01)
 
- **Use Case diagram:**
  - Jiří Matějka (matj27)

- **Use Cases**
  - UC1: Dmitrii Nikolaev
  - UC2: Dmitrii Nikolaev
  - UC3: Dmitrii Nikolaev
  - UC4: Jiří Matějka
  - UC5: Jiří Matějka
  - UC6: Jiří Matějka
  - UC7: Kiril Dumnov
  - UC8: Kiril Dumnov
  - UC9: Václav Jochim
  - UC10: Václav Jochim
  - UC11: Viktor Vašek
  - UC12: Viktor Vašek

- **Class Diagram:**
  - Václav Jochim (jocv00)

- **Návrhy UI:**
  - Viktor Vašek (vasv08)

- **Návrh persistence dat:**
  - Jiří Matějka (matj27)

- **Návrh API pro zjištění počasí:**
  - Dmitrii Nikolaev (nikd01)

- **Testovací případy:**
  - Kirill Dumnov (dumk00)


# 4. Use Case diagram
![usecase_diagram](uploads/15e0f524ab7272fbd20cbac4fa743a8e/usecase_diagram.png)
## 4.1. Specifikace případů užití
[usecase_popis.pdf](uploads/39b71f6fdfaf7a93d8bfb4a2462058b7/usecase_popis.pdf)

# 5. Class diagram
[class-diagram-utils.pdf](uploads/79b997d25080c5237fa3527c50e4e300/class-diagram-utils.pdf)

[class-diagram-svet.pdf](uploads/6035ef609048428302a2864e94520324/class-diagram-svet.pdf)

[class-diagram-obleceni.pdf](uploads/e301a10bfea3d94d9a9713143b783f11/class-diagram-obleceni.pdf)

[overview-diagram.pdf](uploads/0128ae7a1a43aea4d3a8abd59ffbe5b0/overview-diagram.pdf)

# 6. Návrhy UI
- **Jednotlivé okna aplikace:**
[OknaAplikaceNavrhPdf.pdf](uploads/90f68485e2072426196fd701971451b8/OknaAplikaceNavrhPdf.pdf)

Domovská obrazovka
![HomeScreen](uploads/cd0b4c0e9b6b0ceed46e57377b1224b9/HomeScreen.png)

Načtení lokality
![Načti_lokalitu](uploads/ccab3907cec15d405f71a9242e23f4da/Načti_lokalitu.png)

Smazání lokality
![Smaž_lokalitu](uploads/552ff1ea290841e77a59a6d9e40f94e3/Smaž_lokalitu.png)

Přidání oblečení
![PridaniObleceni](uploads/c0ec8c5106d612ef038a051fdc67d72d/PridaniObleceni.png)

Upravit oblečení
![UpravitObleceni](uploads/d81bb290dc8016f0524c017e63e0c4aa/UpravitObleceni.png)

Odstranit oblečení
![OdstranitObleceni](uploads/3a998934c55f58b53ad637b16923d971/OdstranitObleceni.png)

Předpověď oblečení
![Předpověď_oblečení](uploads/575bbc059bd1e844c3080bc400258122/Předpověď_oblečení.png)

Chyba při připojení na API
![Error](uploads/260619c38ea7a45f08e161c83f644142/Error.png)

- **Flow diagram aplikace:**
![PredpovedObleceniDiagram](uploads/bcf549e39266b4679890366b6565b36e/PredpovedObleceniDiagram.jpg)
# 7. Persistence dat, databáze
S ohledem na fakt, že se jedná o datově spíše méně náročnou aplikaci, persistence dat bude realizována JSON databází sestávající ze dvou souborů - Lokality.json a Obleceni.json.

V aplikaci se předpokládá, že jí bude používat pouze jeden uživatel, tedy vešekré oblečení patří právě jemu. Obdobně toto platí i pro lokality, když o všechny uložené lokoality má zájem právě tento jeden uživatel.

Zároveň není třeba udržovat vazbu mezi oblečením a lokalitami, neboť outfit se z oblečení bude sestavovat vždy znovu na základě aktuální předpovědi počasí.

Struktura souborů:
- Lokality.json
  - Tento soubor bude v sobě obsahovat informace o lokacích, do kterých se chystá uživatel vyrazit.
```json
[
  {
    "id":"ID_LOKALITY",
    "nazev":"NAZEV_LOKALITY",
    "zemepisnaSirka":"ZEMEPISNA_SIRKA_LOKALITY",
    "zemepisnaDelka":"ZEMEPISNA_DELKA_LOKALITY",
    "pocatecniCas":"CAS_ODKDY_SE_BUDE_UZIVATEL_V_TETO_LOKALITE_NACHAZET",
    "konecnyCas":"CAS_DOKDY_SE_BUDE_UZIVATEL_V_TETO_LOKALITE_NACHAZET",
    "formalnostObleceni":[
      "MALO"/"STREDNE"/"HODNE"
    ]
  }
]
```
- Obleceni.json
  - V tomto souboru budou uloženy informace o uživatelovo šatníku.
```json
[
  {
    "id":"ID_OBLECENI",
    "nazev":"NAZEV_OBLECENI",
    "vrstva":"VRSTVA_OBLECENI",
    "castTela":"UMISTENI_NA_TELE",
    "minimalniTeplota":"MINIMALNI_PRIJATELNA_TEPLOTA",
    "maximalniTeplota":"MAXIMALNI_PRIJATELNA_TEPLOTA",
    "formalni":"FORMALNOST_OBLECENI"
  }
]
```
## Logický model
![logicky_model_databaze](uploads/029b6e14233dcb349b6f956f72aa4cc5/logicky.png)

## Relační model
![relacni_model_databaze](uploads/ce24633e5ba6a2cc2f723c490ffbb888/relacni.png)

# 8. Definované konvence
- UseCase diagram byl vytvořen CASE nástrojem - programem ASTAH
- Jednotlivé UseCase jsou popsány podle šablony z metodiky MMSP.
- Názvy tříd, atributů, metod v Class diagrame odpovídají notaci PascalCase.
- V Class diagramu jsou jednotlivé třídy rozděleny do příslušných balíčků. Jsou dodržovány klasické Java konvence pro notaci.
- Flow diagram byl vytvořen za použití webové aplikace diagrams.net
- Návrhy obrazovek realizovány ve webové aplikaci MockFlow
- Schéma databáze bylo vytvořeno v programu Oracle DataModeler
- UseCase diagram, Class diagram, modely databáze, testovací případy a jiné pomocné soubory byly všemi členy týmu průběžně ukládány na wiki stránky.
- Při zpracovávaní návrhu jsme komunikovali za pomoci Facebook Messenger, kde jsme probírali a schvalovali jednotlivé návrhy.


# 9. Testovací případy
## 9.1 Testovací případ č.1
- __Název testovacího případu:__  Založení nového outfitu
- __Popis:__ Tento případ testuje založení nového outfitu, tedy use case s identifikátorem UC1. Očekávaným výsledkem je, že program uloží nastavení Spodku, Botů, Vrsku a Čepice od uživatele.
- __Vstupní podmínky:__ Spuštěná aplikace
- __Poznámky:__ V rámci tohoto testu jsou prováděny akce, jež by měly vést k úspěšnému založení outfitu. Dané akce zahrnují zobrazení okna pro založení outfitu, vyplnění vstupních polí a stisknutí tlačítka, jež potvrdí zadané údaje a aplikace se pokusí o přidání nového outfitu.

| Odkaz na testovací data | Akce testera                                    | Reakce systému                                                                                                                                                         | Výsledek (Ok/error) |
|-------------------------|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| 1.                      | Navigace na složku outfity.                     | Aplikace zobrazí záložku outfity.                                                                                                                                      | OK                  |
| 2.                      | Stisknutí tlačítka pro založení nového outfitu. | Zobrazí se formulář pro vyplnění a přiřazení údajů nového outfitu.                                                                                                     | OK                  |
| 3.                      | Vyplnění vstupních polí.                        | Žádná.                                                                                                                                                                 | OK                  |
| 4.                      | Stisknutí tlačítka pro založení nového outfitu. | V případě, že některé vstupní hodnoty nejsou vybrány, požadavek není založen. Pokud jsou všechny hodnoty vyplněny, tak se okno zavře a je aktualizován seznam outfitu. | OK                  |
| Celkový výsledek        | OK                                              |                                                                                                                                                                        |                     |


## 9.2 Testovací případ č.2
- __Název testovacího případu:__  Upravit outfit
- __Popis:__ Tento případ testuje upravení již existujícího outfitu, tedy use case s identifikátorem UC2. Očekávaným výsledkem je, že  program změní nastavení Spodku, Botů, Vrsku a Čepice od uživatele, v outfitu, který již existuje.  
- __Vstupní podmínky:__ Spuštěná aplikace
- __Poznámky:__ V rámci tohoto testu jsou prováděny akce, jež by měly vést k úspěšné změně outfitu. Dané akce zahrnují zobrazení okna pro změnu outfitu, vyplnění vstupních polí a stisknutí tlačítka, jež potvrdí zadané údaje a aplikace se pokusí o změnu outfitu.

| Odkaz na testovací data | Akce testera                            | Reakce systému                                                                                                                                                         | Výsledek (Ok/error) |
|-------------------------|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| 1.                      | Navigace na tlačítko "Uprava oblečení". | Aplikace zobrazí seznam s nastavením.                                                                                                                         | OK                  |
| 2.                      | Stisknutí tlačítka "Upravit oblečení".  | Program ukáže nam vstupní pole na upravu outfitu                                                                                                                       | OK                  |
| 3.                      | Stisknutí tlačítka "Uložit".            | V případě, že některé vstupní hodnoty nejsou vybrány, požadavek není založen. Pokud jsou všechny hodnoty vyplněny, tak se okno zavře a je aktualizován vybraný outfit. | OK                  |
| Celkový výsledek        | OK                                      |                                                                                                                                                                        |                     |


## 9.3 Testovací případ č.3
- __Název testovacího případu:__  Založení nového intervalu mezi daty
- __Popis:__ Tento případ testuje založení nového intervalu mezi daty, tedy use case s identifikátorem UC8. Očekávaným výsledkem je, že  program uloží nastavení data od a data do.
- __Vstupní podmínky:__ Spuštěná aplikace
- __Poznámky:__ V rámci tohoto testu jsou prováděny akce, jež by měly vést k úspěšnému založení ového intervalu mezi daty. Dané akce zahrnují zobrazení okna pro založení nastavení dat, vyplnění vstupních pole od a pole do a stisknutí tlačítka, jež potvrdí zadané údaje a aplikace se pokusí o přidání nového intervalu mezi daty.

| Odkaz na testovací data | Akce testera                             | Reakce systému                        | Výsledek (Ok/error) |
|-------------------------|------------------------------------------|---------------------------------------|---------------------|
| 1.                      | Navigace na gui dat.                     | Aplikace zobrazí gui na výběr dat.    | OK                  |
| 2.                      | Stisknutí tlačítka pro založení data OD. | Zobrazí se kalendář na výběr data OD. | OK                  |
| 3.                      | Stisknutí tlačítka pro založení data DO. | Zobrazí se kalendář na výběr data DO. | OK                  |
| Celkový výsledek        | OK                                       |                                       |                     |


## 9.4 Testovací případ č.4
- __Název testovacího případu:__  Zvolit novou lokalitu
- __Popis:__ Tento případ testuje založení nové lokality, která bude nutná na předpověď oblečení, tedy use case s identifikátorem UC4. Očekávaným výsledkem je, že program uloží nastavení lokace.
- __Vstupní podmínky:__ Spuštěná aplikace
- __Poznámky:__ V rámci tohoto testu jsou prováděny akce, jež by měly vést k úspěšnému založení nastavení lokace. Dané akce zahrnují zobrazení okna pro založení lokace, vyplnění vstupních polí a stisknutí tlačítka, jež potvrdí zadané údaje a aplikace se pokusí o přidání nového nastavení lokace.

| Odkaz na testovací data | Akce testera                                   | Reakce systému                                                                                                                              | Výsledek (Ok/error) |
|-------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| 1.                      | Navigace na gui lokality.                      | Aplikace zobrazí mapu na výběr lokací.                                                                                                      | OK                  |
| 2.                      | Stisknutí tlačítka pro založení nové lokality. | Zobrazí se vybraná lokalita.                                                                                                                | OK                  |
| 3.                      | Stisknutí tlačítka pro založení nové lokality. | V případě, že lokace vybrána není správně, požadavek není akceptován. Pokud lokace vybrána správně, lokalita v nastavení bude aktualizovana. | OK                  |
| Celkový výsledek        | OK                                             |                                                                                                                                             |                     |

## 9.5 Testovací případ č.5
- __Název testovacího případu:__ Načtení lokací
- __Popis:__ Tento případ testuje načtení lokací, tedy use case s identifikátorem UC5. Očekávaným výsledkem je, že  program načte uložené lokace.  
- __Vstupní podmínky:__ Spuštěná aplikace
- __Poznámky:__ V rámci tohoto testu jsou prováděny akce, jež by měly vést k úspěšnému načtení již existujících lokací. Dané akce zahrnují zobrazení okna s seznamem uložených lokalit.

| Odkaz na testovací data | Akce testera                            | Reakce systému                                | Výsledek (Ok/error) |
|-------------------------|-----------------------------------------|-----------------------------------------------|---------------------|
| 1.                      | Navigace na tlačítko "Načtení lokalit". | Aplikace zobrazí tlačítko "Uložené lokality". | OK                  |
| 2.                      | Stisknutí tlačítka "Uložené lokality".  | Program ukáže nam uložené lokality.           | OK                  |
| Celkový výsledek        | OK                                      |                                               |                     |



## 9.6 Testovací případ č.6
- __Název testovacího případu:__  Předpovědět oblečení
- __Popis:__ Tento případ testuje získání předpovědí oblečení na vybrané nastavení teplot a lokace, tedy use case s identifikátorem UC7. Očekávaným výsledkem je, že program sdělí nám správný outfit na vybrané nami nastavení.
- __Vstupní podmínky:__ Spuštěná aplikace, uživatel zadal údaje o datech a lokaci.
- __Poznámky:__ V rámci tohoto testu jsou prováděny akce, jež by měly vést k úspěšné předpovědi oblečení. Dané akce zahrnují zobrazení okna pro založení nastavení dat, lokaci, vyplnění vstupních polí a stisknutí tlačítka "OK", jež potvrdí zadané údaje a aplikace se pokusí předpovědět nam oblečení.

| Odkaz na testovací data | Akce testera               | Reakce systému                  | Výsledek (Ok/error) |
|-------------------------|----------------------------|---------------------------------|---------------------|
| 1.                      | Navigace na tlačítko "OK". | Aplikace zobrazí tlačítko "OK". | OK                  |
| 2.                      | Stisknutí tlačítka "OK".   | Program předpovědí nám oblečení | OK                  |
| Celkový výsledek        | OK                         |                                 |                     
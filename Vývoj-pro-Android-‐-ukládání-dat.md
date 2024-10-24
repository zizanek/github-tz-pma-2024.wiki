## Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Zde jsou nejběžnější způsoby ukládání dat:

### SharedPreferences
- Ukládání jednoduchých klíč-hodnota párů, obvykle pro nastavení aplikace nebo uživatelské preference.
- Data jsou uložena ve formátu XML a dostupná v rámci celé aplikace.
- Hodí se pro malé množství dat, jako jsou nastavení uživatele, stavy přepínačů apod.

#### Základní kroky pro využití SharedPreferences - příklad

**`val sharedPref = getSharedPreferences("myPref", Context.MODE_PRIVATE)`**

**`val editor = sharedPref.edit()`**

`getSharedPreferences("myPref", Context.MODE_PRIVATE)`
- Tato metoda slouží k získání instance **SharedPreferences**, což je úložiště klíč-hodnota používané k ukládání jednoduchých dat (např. textu, čísel nebo boolean hodnot) v Android aplikaci.
- "**myPref**": Tento parametr určuje jméno souboru (v tomto případě myPref), ve kterém budou uloženy data. V systému Android jsou data z **SharedPreferences** ukládána do souboru na úložišti aplikace.
- `Context.MODE_PRIVATE`: Tento parametr určuje režim, ve kterém jsou preference zpřístupněny. `MODE_PRIVATE` znamená, že soubor preferencí je viditelný pouze pro tuto aplikaci a není sdílen s jinými aplikacemi.
- Výsledkem tohoto řádku je objekt SharedPreferences, který umožňuje čtení uložených dat z předchozích spuštění aplikace.










Internal Storage

External Storage

SQLite

Room Database

Content Providers

DataStore

Cloud-based storage

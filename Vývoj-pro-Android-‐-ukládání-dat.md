## Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Zde jsou nejběžnější způsoby ukládání dat:

### SharedPreferences
- Ukládání jednoduchých klíč-hodnota párů, obvykle pro nastavení aplikace nebo uživatelské preference.
- Data jsou uložena ve formátu XML a dostupná v rámci celé aplikace.
- Hodí se pro malé množství dat, jako jsou nastavení uživatele, stavy přepínačů apod.

#### Základní kroky pro využití SharedPreferences - příklad

**`val sharedPref = getSharedPreferences("myPref", Context.MODE_PRIVATE)`**

`getSharedPreferences("myPref", Context.MODE_PRIVATE)`
- Tato metoda slouží k získání instance **SharedPreferences**, což je úložiště klíč-hodnota používané k ukládání jednoduchých dat (např. textu, čísel nebo boolean hodnot) v Android aplikaci.
- "**myPref**": Tento parametr určuje jméno souboru (v tomto případě myPref), ve kterém budou uloženy data. V systému Android jsou data z **SharedPreferences** ukládána do souboru na úložišti aplikace.
- `Context.MODE_PRIVATE`: Tento parametr určuje režim, ve kterém jsou preference zpřístupněny. `MODE_PRIVATE` znamená, že soubor preferencí je viditelný pouze pro tuto aplikaci a není sdílen s jinými aplikacemi.
- Výsledkem tohoto řádku je **objekt SharedPreferences**, který umožňuje čtení uložených dat z předchozích spuštění aplikace.

**`val editor = sharedPref.edit()`**

`sharedPref.edit()`
- Tato metoda vytváří a vrací **SharedPreferences.Editor**, což je objekt, který umožňuje provádět změny v úložišti **SharedPreferences**. Pomocí tohoto editoru se mohou přidávat, upravovat nebo mazat data.
- Například editor umožňuje ukládat hodnoty pomocí metod jako **`putString()`**, **`putInt()`**, **`putBoolean()`**, atd.
- Po provedení změn je potřeba volat metodu **`apply()`** nebo **`commit()`**, aby se změny zapsaly do souboru. `apply()` provádí operaci asynchronně (na pozadí) a commit() synchronně (v hlavním vlákně).

**Vysvětlení procesu:**

1) Získání SharedPreferences
- Nejprve aplikace získá přístup k souboru preferencí pomocí **getSharedPreferences()**. Pokud soubor s názvem "**myPref**" ještě neexistuje, systém ho automaticky vytvoří.
2) Úprava dat:
- Poté je vytvořen **Editor**, který slouží k úpravě dat v preferencích (například přidání nových klíč-hodnota párů nebo aktualizace stávajících hodnot).
 
Tyto dva kroky jsou základem práce se **SharedPreferences** v Androidu, umožňují ukládání a načítání uživatelských dat mezi různými spuštěními aplikace.













Internal Storage

External Storage

SQLite

Room Database

Content Providers

DataStore

Cloud-based storage

### Gradle
- Gradle je nástroj pro automatizaci sestavení (build) projektů, který se v Android vývoji používá k sestavování aplikací. Umožňuje spravovat závislosti (knihovny, které aplikace používá), kompilovat kód, vytvářet APK balíčky, testovat aplikaci a spouštět různé úlohy (tasky), jako je například spuštění testů nebo optimalizace. 
- V Android Studiu je `Gradle` klíčový pro správu projektu – umožňuje nastavit verzi SDK, definovat závislosti, rozlišit mezi vývojovými a produkčními buildy a zjednodušuje celý proces vývoje tím, že automatizuje mnohé úkoly, které by jinak musely být prováděny ručně.

### Postupy pro přístup k prvkům layoutu:
- `findViewById`
- `viewBinding`

**`View binding`** je způsob, jak v Androidu jednoduše pracovat s prvky uživatelského rozhraní, aniž by bylo potřeba používat `findViewById`. Místo toho se automaticky generuje třída pro každý layout soubor, která obsahuje odkazy na všechny prvky v daném layoutu.

**`private lateinit var binding: ActivityMainBinding`**
- `ActivityMainBinding` je typ proměnné `binding`
- Když se používá princip **view bindingu**, Android automaticky generuje třídu pro každý layout soubor.
- V tomto případě Android vytvořil třídu `ActivityMainBinding`, která nám umožňuje snadno přistupovat k prvkům z layoutu activity_main.xml.
- Tento řádek definuje proměnnou `binding`, která nám bude umožňovat jednoduše pracovat s prvky uživatelského rozhraní (layoutu). Proměnnou `binding` ale zatím neinicializujeme – řekneme, že ji inicializujeme (první přiřazení hodnoty) později, až budeme připraveni propojit kód s layoutem. 

#### Výhody viewBinding přístupu
- typová bezpečnost (eliminace vzniku chyb typu ClassCastException)
  - každý prvek rozhraní je automaticky správného typu, což znamená, že se nelze udělat překlep a přiřadit nesprávný typ (např. přiřadit Button místo TextView)
- nemůže dojít k chybě `NullPointerException`
  - přístup k prvkům bude vždy bezpečný, protože jsou přímo vázány na layout
  - nemůže dojít k chybě `NullPointerException`, která může nastat při použití `findViewById`, pokud se pokusíme přistupovat k neexistujícímu prvku
- o něco jednodušší kód
  - stačí pracovat s generovaným objektem bindingu, kde jsou všechny prvky dostupné přímo přes názvy, což zjednodušuje kód a zvyšuje čitelnost 
- výkon - rychlejší zpracování
  - `viewBinding` je efektivnější, protože nedochází k prohledávání stromu prvků při každém volání `findViewById`
  - zlepšuje výkon aplikace zejména v případě složitějšího layoutu

### Intent
- V Androidu je Intent objekt, který umožňuje aplikacím komunikovat mezi sebou nebo v rámci jedné aplikace. Slouží k vyjádření záměru provést nějakou akci, například spustit novou aktivitu, odeslat data nebo vyvolat interakci s jinou aplikací. Intenty mohou být explicitní, kdy cíl (např. konkrétní aktivita) je přesně definován, nebo implicitní, kdy se systém pokusí najít vhodnou aplikaci nebo komponentu, která je schopna provést požadovanou akci. Intenty také umožňují předávat data mezi aktivitami pomocí tzv. "extras", což jsou klíč-hodnota páry přenášené v objektu Intent.
- https://www.geeksforgeeks.org/implicit-and-explicit-intents-in-android-with-examples/



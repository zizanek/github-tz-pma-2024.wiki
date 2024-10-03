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
- V tomto případě Android vytvořil třídu ActivityMainBinding, která nám umožňuje snadno přistupovat k prvkům z layoutu activity_main.xml.
- Tento řádek definuje proměnnou `binding`, která nám bude umožňovat jednoduše pracovat s prvky uživatelského rozhraní (layoutu). Proměnnou `binding` ale zatím neinicializujeme – řekneme, že ji inicializujeme (první přiřazení hodnoty) později, až budeme připraveni propojit kód s layoutem. 

#### Výhody viewBinding přístupu
- typová bezpečnost (eliminace vzniku chyb typu ClassCastException)
  - každý prvek rozhraní je automaticky správného typu, což znamená, že se nelze udělat překlep a přiřadit nesprávný typ (např. přiřadit Button místo TextView)
- nemůže dojít k chybě NullPointerException
- o něco jednodušší kód 
- výkon - rychlejší zpracování


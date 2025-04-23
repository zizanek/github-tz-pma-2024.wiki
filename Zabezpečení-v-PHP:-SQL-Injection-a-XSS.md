## Bezpečnostní prvky v našem PHP projektu

1) Úvod
2) Ochrana proti SQL injection
3) Ochrana proti XSS (Cross-site scripting)

### 1) Úvod

Bezpečnost je jedním z nejdůležitějších aspektů při tvorbě webových aplikací. I zdánlivě malá zranitelnost může vést k úniku dat, nefunkčnosti systému nebo zneužití cizích účtů.

Při vývoji v jazyce PHP je potřeba věnovat pozornost zejména dvěma oblastem:

- **SQL Injection** – nebezpečí, kdy útočník vkládá škodlivý SQL kód místo vstupu
- **XSS (Cross-site scripting)** – útok, kdy útočník vloží škodlivý JavaScript do stránky, která ho následně vykoná

Na našem školním projektu s knihovnou si ukážeme, jak takové útoky fungují, a hlavně, **jak jim účinně předcházet pomocí jednoduchých a doporučených technik**.

> Tento dokument slouží jako shrnutí bezpečnostních principů, které už ve své aplikaci využíváme – a které budete potřebovat i při vlastních projektech (např. blog nebo e-shop).

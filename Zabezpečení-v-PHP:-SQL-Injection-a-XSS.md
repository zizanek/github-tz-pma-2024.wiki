# Bezpečnostní prvky v našem PHP projektu

1) Úvod
2) Ochrana proti SQL injection
3) Ochrana proti XSS (Cross-site scripting)

## 1) Úvod

Bezpečnost je jedním z nejdůležitějších aspektů při tvorbě webových aplikací. I zdánlivě malá zranitelnost může vést k úniku dat, nefunkčnosti systému nebo zneužití cizích účtů.

Při vývoji v jazyce PHP je potřeba věnovat pozornost zejména dvěma oblastem:

- **SQL Injection** – nebezpečí, kdy útočník vkládá škodlivý SQL kód místo vstupu
- **XSS (Cross-site scripting)** – útok, kdy útočník vloží škodlivý JavaScript do stránky, která ho následně vykoná

Na našem školním projektu s knihovnou si ukážeme, jak takové útoky fungují, a hlavně, **jak jim účinně předcházet pomocí jednoduchých a doporučených technik**.

> Tento dokument slouží jako shrnutí bezpečnostních principů, které už ve své aplikaci využíváme – a které budete potřebovat i při vlastních projektech (např. blog nebo e-shop).


### 2) Ochrana proti SQL injection
Co je SQL injection a proč je nebezpečná

Ukázka špatného kódu (bez prepare)

Ukázka správného kódu (s prepare a execute)

Praktický útok, který by mohl smazat tabulku

Jak zjistit oprávnění DB uživatele

## 3) Ochrana proti XSS (Cross-site scripting)
Co je XSS a jak může vypadat útok

Ukázka výpisu bez htmlspecialchars()

Ukázka bezpečného výpisu s htmlspecialchars()

Praktické zadání: Nech studenty zapsat <script> do pole


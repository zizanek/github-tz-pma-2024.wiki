Zdroje těchto informací: 
- https://www.oreilly.com/library/view/android-jetpack-compose/9781803237718/
- https://www.oreilly.com/library/view/android-ui-development/9781801812160/
- https://chatgpt.com/

### Výhody Jetpack Compose

Lepší výkon: Aktualizuje se jen ta část UI, která je ovlivněna změnou stavu.

Jednodušší kód: Nemusí se explicitně řídit aktualizace UI prvků.

Deklarativní styl: Jednodušší definování toho, jak má UI vypadat na základě aktuálního stavu aplikace.

Snadnější správa stavu: Stav a UI jsou úzce propojeny, což zjednodušuje vývoj.

Tento automatický přístup ke správě a vykreslování změn je jedním z důvodů, proč je Jetpack Compose považován za modernější a efektivnější způsob tvorby uživatelského rozhraní.

### Nedostatky Jetpack Compose

Nedostatečná zralost: Jetpack Compose je relativně nová technologie ve srovnání s tradičním XML a View systémem, což znamená, že některé pokročilé funkce a stabilita mohou být stále ve vývoji.

Učící křivka: I když je Jetpack Compose moderní a přehledný, pro vývojáře, kteří jsou zvyklí na XML a tradiční architektury, může být přechod náročný. Deklarativní styl vyžaduje jiné myšlení při práci s UI.

Integrace se staršími projekty: integrace Jetpack Compose do stávajícího kódu (který používá XML a klasický View systém) může být složitější a vyžadovat hybridní přístup (použití obou technologií současně).

Menší ekosystém: I když ekosystém Jetpack Compose rychle roste, ne všechny knihovny třetích stran jsou plně kompatibilní s Compose, takže integrace může být v některých případech složitější než u zavedenějšího systému založeného na XML.

Výkon na starších zařízeních: I když Jetpack Compose optimalizuje přepočty UI, může mít na starších zařízeních a při velkých změnách stavu menší výkonnostní problémy ve srovnání s tradičním View systémem.



### Jetpack Compose Komponenty

- Column a Row
- Box
  - Box je podobný FrameLayout v tradičním Androidu. Umožňuje vkládat prvky na sebe, přičemž každý následující prvek může překrývat předchozí.

```
Box {
    Text("V pozadí")
    Button(onClick = { }) {
        Text("Tlačítko v popředí")
    }
}
```

- Card
- LazyColumn a LazyRow
- Surface
- Divide
- Image
- Snackbar
- AlertDialog
- TextField a OutlinedTextField









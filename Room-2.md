## 25) Implementace kategorie

### Layout přidávání poznámky: `dialog_add_note.xml`
```
    <!-- Label pro Spinner -->
    <TextView
        android:id="@+id/labelCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Kategorie"
        android:textSize="14sp"
        android:textColor="@color/primaryTextColor"
        android:layout_marginTop="12dp" />

    <!-- Spinner pro výběr kategorie -->
    <Spinner
        android:id="@+id/spinnerCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:spinnerMode="dropdown" />
```

### Úprava `CategoryDao.kt`
přidáme funkci `getAllCategories`, která vyhledá kategorii podle názvu

```
    // Najde kategorii podle jejího názvu
    @Query("SELECT * FROM category_table WHERE name = :name LIMIT 1")
    suspend fun getCategoryByName(name: String): Category?
```


### Úprava `MainActivity.kt` pro načítání kategorií
Logika pro načtení kategorií z databáze do Spinneru a jejich přiřazení k poznámce.

#### Nová verze funkce `showAddNoteDialog`
```
private fun showAddNoteDialog() {
    val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
    val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
    val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
    val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)

    // Načtení kategorií z databáze a jejich zobrazení ve Spinneru
    lifecycleScope.launch {
        val categories = database.categoryDao().getAllCategories().first()  // Načteme kategorie
        val categoryNames = categories.map { it.name }  // Převedeme na seznam názvů kategorií
        val adapter = ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        spinnerCategory.adapter = adapter
    }

    val dialog = AlertDialog.Builder(this)
        .setTitle("Přidat poznámku")
        .setView(dialogView)
        .setPositiveButton("Přidat") { _, _ ->
            val title = titleEditText.text.toString()
            val content = contentEditText.text.toString()
            val selectedCategory = spinnerCategory.selectedItem.toString()  // Získáme vybranou kategorii

            // Najdeme ID vybrané kategorie
            lifecycleScope.launch {
                val category = database.categoryDao().getCategoryByName(selectedCategory)
                if (category != null) {
                    addNoteToDatabase(title, content, category.id)
                }
            }
        }
        .setNegativeButton("Zrušit", null)
        .create()

    dialog.show()
}
```
#### Nová verze funkce `addNoteToDatabase`



## 26) XXXXXXX
```

```

## 27) XXXXXXX
```

```

## 28) XXXXXXX
```

```

## 29) XXXXXXX
```

```

## 30) XXXXXXX
```

```

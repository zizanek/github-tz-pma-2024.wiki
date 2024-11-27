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
- musí se zde samozřejmě projevit to, že chceme k poznámce uložit i kategorii

```
private fun addNoteToDatabase(title: String, content: String, categoryId: Int) {
    lifecycleScope.launch {
        val newNote = Note(title = title, content = content, categoryId = categoryId)
        database.noteDao().insert(newNote)  // Vloží poznámku do databáze
        loadNotes()  // Aktualizuje seznam poznámek
    }
}
```

#### Načtení kategorií do databáze
do třídy `MainActivity.kt` přidáme ještě metodu `insertDefaultCategories`, která přidá do tabulky výchozí kategorie, pokud tam ještě nejsou...
```
    private fun insertDefaultCategories() {
        lifecycleScope.launch {
            val defaultCategories = listOf(
                "Osobní",
                "Práce",
                "Nápady"
            )

            for (categoryName in defaultCategories) {
                val existingCategory = database.categoryDao().getCategoryByName(categoryName)
                if (existingCategory == null) {
                    // Kategorie s tímto názvem neexistuje, vložíme ji
                    database.categoryDao().insert(Category(name = categoryName))
                }
            }
        }
    }
```

### Úprava v zobrazování poznámek
- `NoteAdapter.kt` a  `item_note.xml`

#### `item_note.xml`
- nový `TextView` pro zobrazení názvu kategorie
```
<TextView
    android:id="@+id/note_category"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Kategorie"
    android:textColor="@color/secondaryTextColor"
    android:textSize="12sp"
    android:layout_marginTop="4dp" />
```

#### `NoteAdapter.kt`
- úprava funkce `bind`, aby načetl název kategorie z databáze

**konstruktory**
```
private val lifecycleScope: LifecycleCoroutineScope,  // Přidán lifecycleScope
private val database: NoteHubDatabase  // Přidána instance databáze
```

**úprava uvnitř funkce `bind`**
```
            // Ověření, zda categoryId není null
            val categoryId = note.categoryId
            if (categoryId != null) {
                lifecycleScope.launch {
                    val category = database.categoryDao().getCategoryById(categoryId)
                    if (category != null) {
                        binding.noteCategory.text = category.name  // Zobrazíme název kategorie
                    } else {
                        binding.noteCategory.text = "Neznámá kategorie"
                    }
                }
            } else {
                binding.noteCategory.text = "Bez kategorie"  // Pokud není přiřazena žádná kategorie
            }
```


## 26) Možnost vymazat všechny záznamy ve všech tabulkách - jen pro účely testování a ladění
### Úprava `MainActivity.kt` 
- přidáme funkci `clearDatabase` a `resetAutoIncrement` 

```
private fun clearDatabase() {
    lifecycleScope.launch {
        // Smazání všech poznámek
        database.noteDao().deleteAllNotes()

        // Smazání všech kategorií
        database.categoryDao().deleteAllCategories()

        // Resetování auto-increment hodnoty
        resetAutoIncrement("note_table")
        resetAutoIncrement("category_table")
    }
}

private fun resetAutoIncrement(tableName: String) {
    lifecycleScope.launch {
        database.openHelper.writableDatabase.execSQL("DELETE FROM sqlite_sequence WHERE name = '$tableName'")
    }
}

```
### Úprava `NoteDao.kt`
```
@Query("DELETE FROM note_table")
suspend fun deleteAllNotes()
```

### Úprava `CategoryDao.kt`
```
@Query("DELETE FROM category_table")
suspend fun deleteAllCategories()
```

### Úprava funkce `onCreate`
- z ní budeme funkci `clearDatabase`, když to budeme potřebovat
- standartně ale necháme zakomentováno

```
    // Pro účely ladění: odkomentujeme jen v případě, že chceme  vymazat tabulky a resetovat ID
    // clearDatabase()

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

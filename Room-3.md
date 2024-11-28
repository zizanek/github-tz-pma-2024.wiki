## 27) Filtrování a řazení poznámek 

Chceme:
- Filtrace podle kategorie
- Řazení podle názvu vzestupně a sestupně


### Úprava hlavního layoutu `activity_main.xml`
- Přidáme do layoutu **Spinner** (pro výběr kategorie) a tlačítka (nebo jiný mechanismus) pro řazení.

Kompletní nový kód `activity_main.xml`    
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- Spinner pro filtrování podle kategorie -->
    <Spinner
        android:id="@+id/spinnerFilterCategory"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_margin="16dp" />

    <!-- Tlačítko pro řazení podle názvu -->
    <Button
        android:id="@+id/btnSortByName"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_toEndOf="@id/spinnerFilterCategory"
        android:layout_marginStart="16dp"
        android:layout_marginTop="16dp"
        android:text="Řadit podle názvu" />

    <!-- RecyclerView pro seznam poznámek -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_below="@id/spinnerFilterCategory"
        android:padding="16dp" />

    <!-- FAB pro přidání nové poznámky -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fabAddNote"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignParentEnd="true"
        android:layout_margin="16dp"
        android:contentDescription="Přidat poznámku"
        android:src="@drawable/baseline_add_box_24"
        app:backgroundTint="@color/primaryColor"
        app:tint="@color/white" />
</RelativeLayout>
```


### Logika pro filtrování a řazení `MainActivity.kt`

#### proměnné pro sledování aktuálního stavu řazení
- přidáme jako proměnné na úrovni třídy `MainActivity` (tzn. přímo pod deklaraci zmíněné třídy)
 
```
// Přidání proměnných pro filtrování a řazení
private var isNameAscending = true // Pro sledování stavu řazení podle názvu
private var currentCategory: String = "Vše" // Aktuálně vybraná kategorie
```


#### Přidáme následující nové funkce `setupUI`, `setupFilterSpinner`, `setupSortButtons`
```
    private fun setupUI() {
        setupFilterSpinner()
        setupSortButtons()
    }

    private fun setupFilterSpinner() {
        lifecycleScope.launch {
            val categories = database.categoryDao().getAllCategories().first()
            val categoryNames = categories.map { it.name }.toMutableList()
            categoryNames.add(0, "Vše") // Přidáme možnost "Vše"

            val adapter = ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
            adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
            binding.spinnerFilterCategory.adapter = adapter

            // Nastavení OnItemSelectedListener
            binding.spinnerFilterCategory.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {
                override fun onItemSelected(parent: AdapterView<*>?, view: View?, position: Int, id: Long) {
                    currentCategory = categoryNames[position]
                    loadNotes() // Načte poznámky podle vybrané kategorie
                }

                override fun onNothingSelected(parent: AdapterView<*>?) {
                    // Není třeba nic dělat, když není nic vybráno
                }
            }
        }
    }

    private fun setupSortButtons() {
        binding.btnSortByName.setOnClickListener {
            isNameAscending = !isNameAscending
            loadNotes()
        }
    }


```

#### Upravíme funkci `loadNotes`
- nový aktuální kód funkce `loadNotes`
```
 private fun loadNotes() {
        lifecycleScope.launch {
            var notes = if (currentCategory == "Vše") {
                database.noteDao().getAllNotes().first()
            } else {
                val category = database.categoryDao().getCategoryByName(currentCategory)
                if (category != null) {
                    database.noteDao().getNotesByCategoryId(category.id).first()
                } else {
                    emptyList()
                }
            }

            // Aplikujeme řazení podle názvu
            if (isNameAscending) {
                notes = notes.sortedWith(compareBy { it.title?.lowercase() ?: "" }) // Ignorujeme velká/malá písmena
            } else {
                notes = notes.sortedWith(compareByDescending { it.title?.lowercase() ?: "" })
            }

            // Aktualizace RecyclerView
            noteAdapter = NoteAdapter(
                notes = notes,
                onDeleteClick = { note -> deleteNote(note) },
                onEditClick = { note -> editNote(note) },
                lifecycleScope = lifecycleScope,
                database = database
            )
            binding.recyclerView.adapter = noteAdapter
        }
    }
```

#### úprava metody `onCreate`
```
  // Nastavení uživatelského rozhraní (filtry, řazení atd.)
  setupUI()
```


### Úprava `NoteDao.kt`
- Do `NoteDao` přidáme metodu pro filtrování podle kategorie
```
@Query("SELECT * FROM note_table WHERE categoryId = :categoryId")
fun getNotesByCategoryId(categoryId: Int): Flow<List<Note>>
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
## 07) Přidání Firebase do projektu: 

### Vytvoření projektu
- https://console.firebase.google.com/
- Přidáme nový projekt.
- Zadáme jeho název např. **SharedTaskList** (pozn: já použiji **SharedTaskListPriprava**).
- Zadáním názvu se nám vytvoří se nám také **project ID** - to případně můžeme upravit.

- V dalším kroku můžeme přidat možnosti Google Analytics - pro naše účely je v podstatě jedno, zda to necháme nebo ne.
- Pokračujeme až k tlačítku **Create project** - projekt se následně chvíli připravuje.

### Přidání aplikace do projektu
- Jakmile je projekt vytvořený, klikneme na ikonku **Add App** (Přidat aplikaci).
- Vybereme Android.
- Zadejte název balíčku vaší aplikace (např. `com.example.myapp015asharedtasklist`).
  - Najdeme jej v souboru `AndroidManifest.xml` nebo v nastavení projektu.
  - Musí být přesně stejný jako v aplikaci, včetně části com.example nebo jiného prefiksu. Je to klíčový identifikátor aplikace, který Firebase využívá pro správné propojení.
- Můžeme vyplnit **App Nickname**: volitelné, například „SharedTaskList“.
- SHA-1 Key: Zatím můžeme přeskočit (vyžaduje se pro autentizaci).
- Potvrdíme kliknutím na **Register app**

### Stažení JSON souboru
- Po dokončení nastavení stáhneme soubor `google-services.json`.
- Tento soubor umístíme do složky `app/` v našem projektu.

## 08) Přidání Firebase SDK do našeho Android projektu 

- Otevřeme `build.gradle` na úrovni projektu.
- do sekce `plugins` přidáme

```
// Add the dependency for the Google services Gradle plugin
id("com.google.gms.google-services") version "4.4.2" apply false

```
- Otevřeme `build.gradle` na úrovni modulu (app) a přidáme:
```
plugins {
  //id("com.android.application")

  // Add the Google services Gradle plugin
  id("com.google.gms.google-services")

  ...
}
```

```
dependencies {
  // Import the Firebase BoM
  implementation(platform("com.google.firebase:firebase-bom:33.6.0"))


  // TODO: Add the dependencies for Firebase products you want to use
  // When using the BoM, don't specify versions in Firebase dependencies
  implementation("com.google.firebase:firebase-analytics")


  // Add the dependencies for any other desired Firebase products
  // https://firebase.google.com/docs/android/setup#available-libraries
}
```

#### Nyní je nutné provést Gradle synchronizaci.

## 09) Firebase inicializace 
- ještě jednou otevřeme `build.gradle` na úrovni modulu (app) a přidáme:
```
implementation (platform("com.google.firebase:firebase-firestore"))  // Firestore SDK
```

- Vyzkoušíme, zda je Firebase připravená
- do `MainActivity` do funkce `onCreate` přidáme (vypíše se to do LogCat)
```
// Inicializace Firebase
FirebaseApp.initializeApp(this)
println("Firebase initialized successfully")
```


## 10) Vytvoření kolekce ve Firestore 
- Otevřeme Firebase Console (https://console.firebase.google.com/)
- Vybereme svůj projekt.
- Povolíme Firestore
  - Na levém panelu klikneme na **Build > Firestore Database**
  - Klikneme na **Create Database** a vybereme **Start in test mode** (testovací režim, povolené čtení i zápis).

- **Vytvoříme kolekci**
  - Klikneme na **Start Collection** (Začít kolekci).
  - Zadáme název kolekce, například **tasks**.
  - Přidáme ukázkový dokument s libovolnými daty (např. name: "Test Task", assignedTo: "", isCompleted: false).
  - Klikneme na Save.

```

```

## 11) Úpravy kódu pro Firestore 
- Do `MainActivity` přidáme inicializaci Firestore:

```
import com.google.firebase.firestore.FirebaseFirestore

private lateinit var firestore: FirebaseFirestore
```

- ve funkci `onCreate` inicializujeme Firestore
```
firestore = FirebaseFirestore.getInstance()
```

#### ukládání úkolů do Firestore
- upravená funkce `addTask`
```
private fun addTask(name: String) {
    val newTask = Task(
        id = firestore.collection("tasks").document().id, // Vygenerujeme ID
        name = name,
        isCompleted = false,
        assignedTo = ""
    )

    // Uložíme úkol do Firestore
    firestore.collection("tasks").document(newTask.id).set(newTask)
        .addOnSuccessListener {
            tasks.add(newTask)
            taskAdapter.notifyItemInserted(tasks.size - 1)
            println("Task added to Firestore: $name")
        }
        .addOnFailureListener { e ->
            println("Error adding task: ${e.message}")
        }
}

```



#### Načítání úkolů z Firestore
- přidáme funkci `loadTasksFromFirestore` a použijeme ji místo funkce `loadTasks`
```
private fun loadTasksFromFirestore() {
    firestore.collection("tasks").get()
        .addOnSuccessListener { result ->
            tasks.clear()
            for (document in result) {
                val task = document.toObject(Task::class.java)
                tasks.add(task)
            }
            taskAdapter.notifyDataSetChanged()
            println("Tasks loaded from Firestore")
        }
        .addOnFailureListener { e ->
            println("Error loading tasks: ${e.message}")
        }
}

```
- ve funkci `onCreate` provedeme tyto změny
```
// Simulace načtení dat
// loadTasks()

// Načtení úkolů z firestore db
loadTasksFromFirestore()
```

### !!! Aplikace by nyní po startu měla načítat data z Firestore kolekce, ale místo toho padá
- zkuste zjistit proč ???


#### Aktualizace úkolů v reálném čase
- Přidáme funkci `loadTasksFromFirestore`

```
private fun loadTasksFromFirestore() {
    firestore.collection("tasks").get()
        .addOnSuccessListener { result ->
            tasks.clear()
            for (document in result) {
                val task = document.toObject(Task::class.java)
                tasks.add(task)
            }
            taskAdapter.notifyDataSetChanged()
            println("Tasks loaded from Firestore")
        }
        .addOnFailureListener { e ->
            println("Error loading tasks: ${e.message}")
        }
}
```

- do funkce `onCreate` přidáme volání funkce `loadTasksFromFirestore`
```
loadTasksFromFirestore()
```

## 12) XXXXx 
- XXXX

```

```

## 13) XXXXx 
- XXXX

```

```

## 14) XXXXx 
- XXXX

```

```

## 15) XXXXx 
- XXXX

```

```
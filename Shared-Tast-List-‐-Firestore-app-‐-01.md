## 00) Gradle
```
compileSdk = 35
```

```
buildFeatures {
        viewBinding = true
    }
```

```

```

```

```

## 01) Vytvoření hlavního layoutu `activity_main.xml`
```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <!-- RecyclerView for displaying the list of tasks -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewTasks"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@+id/fabAddTask"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:padding="8dp"
        tools:listitem="@layout/item_task" />

    <!-- FloatingActionButton for adding a new task -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fabAddTask"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_margin="16dp"
        android:contentDescription="Add Task"
        android:src="@drawable/baseline_add_24"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

## 02) Vytvoření layoutu `item_task.xml`
- klikneme pravým tlačítkem na složku res/layout
- zvolíme `New > Layout resource file`
- pojmenujeme soubor `item_task`
- klikneme na `OK`

```
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="8dp">

    <!-- Název úkolu -->
    <TextView
        android:id="@+id/tvTaskName"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="8dp"
        android:text="Task Name"
        android:textSize="16sp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="@id/cbTaskCompleted"
        app:layout_constraintEnd_toStartOf="@id/cbTaskCompleted" />

    <!-- Checkbox -->
    <CheckBox
        android:id="@+id/cbTaskCompleted"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Completed"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@id/tvAssignedTo" />

    <!-- Jméno/přezdívka -->
    <TextView
        android:id="@+id/tvAssignedTo"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="Assigned to: None"
        android:textSize="14sp"
        android:layout_marginTop="4dp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@id/cbTaskCompleted" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

## 03) Vytvoření datového modelu `Task`
- zde vytvoříme datovou strukturu pro úkoly

```
data class Task(
    val id: String, // Identifikátor úkolu (pro Firestore)
    var name: String, // Název úkolu
    var isCompleted: Boolean = false, // Stav dokončení
    var assignedTo: String = "" // Kdo si úkol vzal
)
```

## 04) Vytvoření třídy `TaskAdapter`
- vytvoříme a nastavíme **RecyclerView adaptér**, který zobrazí naše úkoly v seznamu. 

```
package com.example.myapp015asharedtasklist

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.RecyclerView
import com.example.myapp015asharedtasklist.databinding.ItemTaskBinding

class TaskAdapter(
    private val tasks: List<Task>, // Seznam úkolů
    private val onTaskChecked: (Task) -> Unit // Callback pro změnu stavu úkolu
) : RecyclerView.Adapter<TaskAdapter.TaskViewHolder>() {

    inner class TaskViewHolder(private val binding: ItemTaskBinding) : RecyclerView.ViewHolder(binding.root) {
        fun bind(task: Task) {
            binding.tvTaskName.text = task.name
            binding.cbTaskCompleted.isChecked = task.isCompleted
            binding.tvAssignedTo.text = if (task.assignedTo.isNotEmpty()) {
                "Assigned to: ${task.assignedTo}"
            } else {
                "Assigned to: None"
            }

            binding.cbTaskCompleted.setOnCheckedChangeListener { _, isChecked ->
                task.isCompleted = isChecked
                onTaskChecked(task)
            }

            // Logika pro zarezervování úkolu
            binding.root.setOnClickListener {
                if (task.assignedTo.isEmpty()) {
                    task.assignedTo = "YourName" // Zatím hardcoded, později to bude dynamické
                    binding.tvAssignedTo.text = "Assigned to: ${task.assignedTo}"
                    onTaskChecked(task)
                }
            }
        }
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): TaskViewHolder {
        val binding = ItemTaskBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return TaskViewHolder(binding)
    }

    override fun onBindViewHolder(holder: TaskViewHolder, position: Int) {
        holder.bind(tasks[position])
    }

    override fun getItemCount(): Int = tasks.size
}
```

## 05) Úprava `MainActivity.kt`
- upravíme hlavní kód
- přidáme funkce `loadTasks` a `updateTask`

- aktuální verze kódu v `MainActivity.kt`

```
package com.example.myapp015asharedtasklist

import android.os.Bundle
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.myapp015asharedtasklist.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private val tasks = mutableListOf<Task>() // Lokální seznam úkolů
    private lateinit var taskAdapter: TaskAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Inicializace RecyclerView
        taskAdapter = TaskAdapter(tasks) { task ->
            updateTask(task) // Callback pro změnu úkolu
        }
        binding.recyclerViewTasks.layoutManager = LinearLayoutManager(this)
        binding.recyclerViewTasks.adapter = taskAdapter

        // Simulace načtení dat
        loadTasks()
    }

    private fun loadTasks() {
        tasks.add(Task("1", "Buy groceries", isCompleted = false, assignedTo = "Alice"))
        tasks.add(Task("2", "Clean the house", isCompleted = false, assignedTo = ""))
        tasks.add(Task("3", "Prepare presentation", isCompleted = true, assignedTo = "Bob"))
        taskAdapter.notifyDataSetChanged()
    }

    private fun updateTask(task: Task) {
        // Tady později napojíme Firestore update
        println("Task updated: ${task.name}, completed: ${task.isCompleted}")
    }
}
```


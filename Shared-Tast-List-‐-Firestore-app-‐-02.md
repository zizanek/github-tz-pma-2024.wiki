## 06) Logika pro tlačítko
- do funkce `onCreate` v `MainActivity` přidáme

```
    // Nastavení logiky pro FloatingActionButton
    binding.fabAddTask.setOnClickListener {
        showAddTaskDialog()
    }
```

- v `MainActivity` vytvoříme funkci `showAddTaskDialog`, která zobrazí dialogové okno, kde uživatel zadá název nového úkolu
```
    private fun showAddTaskDialog() {
        val builder = AlertDialog.Builder(this)
        builder.setTitle("Add Task")

        // Vytvoření vstupního pole
        val input = EditText(this)
        input.hint = "Task name"
        input.inputType = InputType.TYPE_CLASS_TEXT
        builder.setView(input)

        // Tlačítka dialogu
        builder.setPositiveButton("Add") { _, _ ->
            val taskName = input.text.toString()
            if (taskName.isNotBlank()) {
                addTask(taskName)
            } else {
                Toast.makeText(this, "Task name cannot be empty", Toast.LENGTH_SHORT).show()
            }
        }
        builder.setNegativeButton("Cancel") { dialog, _ ->
            dialog.cancel()
        }

        builder.show()
    }
```
- v `MainActivity` vytvoříme funkci `addTask`, která přidá nový úkol do seznamu a aktualizuje zobrazení
```
private fun addTask(name: String) {
    val newTask = Task(
        id = (tasks.size + 1).toString(), // Generujeme jednoduché ID
        name = name,
        isCompleted = false,
        assignedTo = "" // Zatím nepřiřazené
    )
    tasks.add(newTask)
    taskAdapter.notifyItemInserted(tasks.size - 1)
}
```
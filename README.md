# listabox
import tkinter as tk
from tkinter import messagebox

class TaskApp:
    def __init__(self, root):
        # Configuración de la ventana principal
        self.root = root
        self.root.title("Gestor de Tareas")
        self.root.geometry("400x500")

        # Lista donde se guardan las tareas (texto + estado)
        self.tasks = []

        # ====== CAMPO DE ENTRADA ======
        self.entry_task = tk.Entry(root, width=30, font=("Arial", 12))
        self.entry_task.pack(pady=10)

        # ====== BOTONES ======
        tk.Button(root, text="Añadir", command=self.add_task).pack(pady=5)
        tk.Button(root, text="Completar", command=self.complete_task).pack(pady=5)
        tk.Button(root, text="Eliminar", command=self.delete_task).pack(pady=5)

        # ====== LISTA VISUAL ======
        self.listbox = tk.Listbox(root, width=40, height=15)
        self.listbox.pack(pady=10)

        # ====== ATAJOS DE TECLADO ======
        root.bind("<Return>", lambda event: self.add_task())   # Enter → añadir
        root.bind("<c>", lambda event: self.complete_task())   # C → completar
        root.bind("<Delete>", lambda event: self.delete_task())# Delete → eliminar
        root.bind("<Escape>", lambda event: root.quit())       # Escape → salir

    # =========================================================
    # FUNCIÓN: AGREGAR TAREA
    # =========================================================
    def add_task(self):
        # Obtener el texto del campo de entrada
        task_text = self.entry_task.get().strip()

        # Validar que no esté vacío
        if task_text == "":
            messagebox.showwarning("Aviso", "Escribe una tarea")
            return

        # Guardar la tarea como diccionario (texto + estado)
        self.tasks.append({
            "text": task_text,
            "completed": False
        })

        # Actualizar la lista visual
        self.update_listbox()

        # Limpiar el campo de entrada
        self.entry_task.delete(0, tk.END)

    # =========================================================
    # FUNCIÓN: COMPLETAR TAREA
    # =========================================================
    def complete_task(self):
        try:
            # Obtener el índice de la tarea seleccionada
            index = self.listbox.curselection()[0]

            # Cambiar el estado a completado
            self.tasks[index]["completed"] = True

            # Actualizar la lista visual
            self.update_listbox()

        except IndexError:
            # Si no hay selección
            messagebox.showwarning("Aviso", "Selecciona una tarea")

    # =========================================================
    # FUNCIÓN: ELIMINAR TAREA
    # =========================================================
    def delete_task(self):
        try:
            # Obtener índice de la tarea seleccionada
            index = self.listbox.curselection()[0]

            # Eliminar tarea de la lista
            del self.tasks[index]

            # Actualizar la lista visual
            self.update_listbox()

        except IndexError:
            messagebox.showwarning("Aviso", "Selecciona una tarea")

    # =========================================================
    # FUNCIÓN: ACTUALIZAR LISTA VISUAL
    # =========================================================
    def update_listbox(self):
        # Limpiar toda la lista
        self.listbox.delete(0, tk.END)

        # Recorrer todas las tareas
        for task in self.tasks:
            if task["completed"]:
                # Mostrar con check si está completada
                self.listbox.insert(tk.END, "✔ " + task["text"])
            else:
                # Mostrar normal si está pendiente
                self.listbox.insert(tk.END, task["text"])


# ====== EJECUCIÓN DEL PROGRAMA ======
if __name__ == "__main__":
    root = tk.Tk()
    app = TaskApp(root)
    root.mainloop()

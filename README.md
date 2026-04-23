# AWGM
import tkinter as tk
from tkinter import ttk, messagebox
import requests
import json
import os

class GitHubUserFinder:
    def __init__(self, root):
        self.root = root
        self.root.title("GitHub User Finder")
        self.root.geometry("800x600")

        # Переменные
        self.search_query = tk.StringVar()
        self.favorites = []

        self.load_favorites()
        self.setup_ui()

    def setup_ui(self):
        # Поле ввода для поиска
        ttk.Label(self.root, text="Поиск пользователя GitHub:").grid(row=0, column=0, padx=10, pady=5, sticky="w")
        search_entry = ttk.Entry(self.root, textvariable=self.search_query, width=40)
        search_entry.grid(row=0, column=1, padx=10, pady=5, sticky="ew")
        ttk.Button(self.root, text="Найти", command=self.search_user).grid(row=0, column=2, padx=10, pady=5)

        # Список результатов поиска
        ttk.Label(self.root, text="Результаты поиска:").grid(row=1, column=0, padx=10, pady=5, sticky="w")
        self.results_listbox = tk.Listbox(self.root, height=15)
        self.results_listbox.grid(row=2, column=0, columnspan=3, padx=10, pady=5, sticky="nsew")

        # Кнопка добавления в избранное
        ttk.Button(self.root, text="Добавить в избранное", command=self.add_to_favorites).grid(row=3, column=0, padx=10, pady=10)

        # Таблица избранных пользователей
        ttk.Label(self.root, text="Избранные пользователи:").grid(row=4, column=0, padx=10, pady=5, sticky="w")
        columns = ("Username", "Name", "Public Repos", "Followers")
        self.favorites_tree = ttk.Treeview(self.root, columns=columns, show="headings", height=8)
        for col in columns:
            self.favorites_tree.heading(col, text=col)
            self.favorites_tree.column(col, width=120)
        self.favorites_tree.grid(row=5, column=0, columnspan=3, padx=10, pady=5, sticky="nsew")

        # Настройка растягивания элементов
        self.root.columnconfigure(1, weight=1)
        self.root.rowconfigure(2, weight=1)
        self.root.rowconfigure(5, weight=1)

    def search_user(self):
        query = self.search_query.get().strip()

        # Проверка корректности ввода
        if not query:
            messagebox.showerror("Ошибка", "Поле поиска не должно быть пустым!")
            return

        try:
            # Запрос к GitHub API
            url = f"https://api.github.com/users/{query}"
            response = requests.get(url)

            if response.status_code == 200:
                user_data = response.json()
                self.display_user_info(user_data)
            else:
                messagebox.showerror("Ошибка", f"Пользователь '{query}' не найден!")
        except requests.exceptions.RequestException as e:
            messagebox.showerror("Ошибка сети", f"Не удалось подключиться к GitHub API: {e}")

    def display_user_info(self, user_data):
        # Очистка списка результатов
        self.results_listbox.delete(0, tk.END)

        # Отображение информации о пользователе
        info = [
            f"Имя: {user_data.get('name', 'Не указано')}",
            f"Логин: {user_data['login']}",
            f"Публичные репозитории: {user_data['public_repos']}",
            f"Подписчики: {user_data['followers']}",
            f"Местоположение: {user_data.get('location', 'Не указано')}"
        ]

        for item in info:
            self.results_listbox.insert(tk.END, item)

    def add_to_favorites(self):
        selection = self.results_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Сначала найдите пользователя!")
            return

        # Извлекаем имя пользователя из отображаемой информации
        user_line = self.results_listbox.get(selection[0])
        if user_line.startswith("Логин: "):
            username = user_line.replace("Логин: ", "")
        else:
            messagebox.showerror("Ошибка", "Не удалось определить имя пользователя!")
            return

        # Проверяем, не добавлен ли уже пользователь
        if any(fav["login"] == username for fav in self.favorites):
            messagebox.showinfo("Информация", "Пользователь уже в избранном!")
            return

        # Получаем полную информацию о пользователе
        try:
            url = f"https://api.github.com/users/{username}"
            response = requests.get(url)
            if response.status_code == 200:
                user_data = response.json()
                favorite = {
                    "login": user_data["login"],
                    "name": user_data.get("name", "Не указано"),
                    "public_repos": user_data["public_repos"],
                    "followers": user_data["followers"]
                }
                self.favorites.append(favorite)
                self.update_favorites_table()
                self.save_favorites()
                messagebox.showinfo("Успех", f"Пользователь {username} добавлен в избранное!")
            else:
                messagebox.showerror("Ошибка", "Не удалось получить данные пользователя!")
        except requests.exceptions.RequestException as e:
            messagebox.showerror("Ошибка сети", f"Ошибка при добавлении в избранное: {e}")

    def update_favorites_table(self):
        # Очистка таблицы
        for item in self.favorites_tree.get_children():
            self.favorites_tree.delete(item)
        # Заполнение таблицы
        for fav in self.favorites:
            self.favorites_tree.insert("", "end", values=(
                fav["login"],
                fav["name"],
                fav["public_repos"],
                fav["followers"]
            ))

    def save_favorites(self):
        with open("favorites.json", "w", encoding="utf-8") as f:
            json.dump(self.favorites, f, indent=4, ensure_ascii=False)

    def load_favorites(self):
        if os.path.exists("favorites.json"):
            with open("favorites.json", "r", encoding="utf-8") as f:
                self.favorites = json.load(f)
            self.update_favorites_table()

if __name__ == "__main__":
    root = tk.Tk()
    app = GitHubUserFinder(root)
    root.mainloop()

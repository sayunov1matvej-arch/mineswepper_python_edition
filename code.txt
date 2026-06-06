import tkinter as tk
from tkinter import messagebox
import random
import sys

sys.setrecursionlimit(100000)

class Minesweeper:
    def __init__(self, root):
        self.root = root
        self.root.title("Сапёр на Python")

        # Настройки игры
        self.rows = 30
        self.cols = 46
        self.mines_min = 100
        self.mines_max = 200
        self.placed_mines = 0
        self.buttons = {}
        self.board = {}
        self.is_game_over = False
        self.restart = False

    def start(self):
        self.create_widgets()
        self.setup_game()

    def create_widgets(self):
        # Фрейм для сетки кнопок
        self.grid_frame = tk.Frame(self.root)
        self.grid_frame.pack(padx=10, pady=10)

        # Создаем сетку кнопок
        for r in range(self.rows):
            for c in range(self.cols):
                btn = tk.Button(self.grid_frame, width=3, height=1, font=('Helvetica', 12, 'bold'), command=lambda row=r, col=c: self.left_click(row, col))
                btn.grid(row=r, column=c)
                btn.bind("<Button-3>", lambda event, row=r, col=c: self.right_click(row, col))
                self.buttons[(r, c)] = btn

        # Кнопка перезапуска
        self.menubuttons = tk.Frame(self.root)
        self.menubuttons.pack(padx=10, pady=10)
        self.restart_btn = tk.Button(self.menubuttons, text="Новая игра", command=self.restart_game)
        self.restart_btn.grid(column=0, row=0)
        self.exitbt = tk.Button(self.menubuttons, text="выйти", command=self.exit_game)
        self.exitbt.grid(column=1, row=0)
        self.mc = tk.Label(text="")
        self.mc.pack()

    def setup_game(self):
        # Инициализация пустого поля
        self.mines_count = random.randint(self.mines_min, self.mines_max)
        self.placed_mines = 0
        self.mc.configure(text=f"mines count: {self.mines_count} || placed mines: {self.placed_mines}")

        for r in range(self.rows):
            for c in range(self.cols):
                self.board[(r, c)] = {'is_mine': False, 'count': 0, 'is_open': False, 'is_flag': False}
                self.root.update()

    def place_mines(self, first_row, first_col):
        # Расстановка мин случайным образом, исключая первую нажатую клетку
        available_cells = list(self.board.keys())
        available_cells.remove((first_row, first_col))

        mines = random.sample(available_cells, self.mines_count)
        for r, c in mines:
            self.board[(r, c)]['is_mine'] = True

        # Подсчет чисел вокруг мин
        for r in range(self.rows):
            for c in range(self.cols):
                if not self.board[(r, c)]['is_mine']:
                    count = self.get_mine_count(r, c)
                    self.board[(r, c)]['count'] = count

    def get_mine_count(self, r, c):
        count = 0
        for row in range(max(0, r - 1), min(self.rows, r + 2)):
            for col in range(max(0, c - 1), min(self.cols, c + 2)):
                if self.board[(row, col)]['is_mine']:
                    count += 1
        return count

    def left_click(self, r, c):
        if self.is_game_over or self.board[(r, c)]['is_flag']:
            return

        # Расставляем мины только при первом клике, чтобы не подорваться сразу
        if not any(cell['is_open'] for cell in self.board.values()):
            self.place_mines(r, c)

        cell = self.board[(r, c)]
        if cell['is_mine']:
            self.game_over(r, c)
        else:
            self.open_cell(r, c)
            self.check_win()

    def right_click(self, r, c):
        if self.is_game_over or self.board[(r, c)]['is_open']:
            return

        cell = self.board[(r, c)]
        btn = self.buttons[(r, c)]

        if not cell['is_flag']:
            cell['is_flag'] = True
            btn.config(text="🚩", fg="red")
            self.placed_mines += 1
        else:
            cell['is_flag'] = False
            btn.config(text="")
            self.placed_mines -= 1
        self.mc.configure(text=f"mines count: {self.mines_count} || placed mines: {self.placed_mines}")

    def open_cell_rc(self, r, c):
        cell = self.board[(r, c)]
        if cell['is_open'] or cell['is_flag']:
            return

        cell['is_open'] = True
        btn = self.buttons[(r, c)]
        btn.config(relief=tk.SUNKEN)

        count = cell['count']
        if count > 0:
            colors = {1: 'blue', 2: 'green', 3: 'red', 4: 'purple', 5: 'maroon', 6: 'turquoise', 7:"black", 8:"black"}
            btn.config(text=str(count), fg=colors.get(count))
        else:
            open_queue = []
            btn.config(text="")
            btn.config(relief=tk.SUNKEN, state=tk.DISABLED)
            # Рекурсивное открытие пустых клеток вокруг
            for row in range(max(0, r - 1), min(self.rows, r + 2)):
                for col in range(max(0, c - 1), min(self.cols, c + 2)):
                    if not (row == r and col == c):
                        open_queue.append((row, col))
            for item in open_queue:
                self.open_cell_rc(item[0], item[1])

    def open_cell(self, r, c):
        cell = self.board[(r, c)]
        if cell['is_open'] or cell['is_flag']:
            return

        cell['is_open'] = True
        btn = self.buttons[(r, c)]
        btn.config(relief=tk.SUNKEN)

        count = cell['count']
        if count > 0:
            colors = {1: 'blue', 2: 'green', 3: 'red', 4: 'purple', 5: 'maroon', 6: 'turquoise', 7:"black", 8:"black"}
            btn.config(text=str(count), fg=colors.get(count))
        else:
            self.restart_btn.configure(state="disabled")
            open_queue = []
            btn.config(text="")
            btn.config(relief=tk.SUNKEN, state=tk.DISABLED)
            # Рекурсивное открытие пустых клеток вокруг
            for row in range(max(0, r - 1), min(self.rows, r + 2)):
                for col in range(max(0, c - 1), min(self.cols, c + 2)):
                    if not (row == r and col == c):
                        open_queue.append((row, col))
            for item in open_queue:
                self.open_cell_rc(item[0], item[1])
            self.restart_btn.configure(state="normal")

    def game_over(self, trigger_r, trigger_c):
        self.is_game_over = True

        # Открываем все мины
        for (r, c), cell in self.board.items():
            btn = self.buttons[(r, c)]
            if cell['is_mine']:
                btn.config(text="💣", bg="red", fg="white")
            btn.config(state=tk.DISABLED)
            self.root.update()

        # Красим взрвавшуюся мину
        self.buttons[(trigger_r, trigger_c)].config(bg="orange")

    def check_win(self):
        # Победа, если открыты все безопасные клетки
        safe_cells = [cell for cell in self.board.values() if not cell['is_mine']]
        if all(cell['is_open'] for cell in safe_cells):
            for r in range(self.rows):
                for c in range(self.cols):
                    if self.board[(r, c)]['is_mine'] and not self.board[(r, c)]["is_flag"]:
                        self.right_click(r, c)
                        print(f"mine {r} {c}")
            self.is_game_over = True
            messagebox.showinfo("Победа", "Поздравляем, вы выиграли!")

    def restart_game(self):
        for _, btn in self.buttons.items():
            btn.config(text="", bg="SystemButtonFace", relief=tk.RAISED, state=tk.NORMAL)
        self.is_game_over = False
        self.setup_game()
    def exit_game(self):
        if messagebox.askyesno(message="выйти из игры?"):
            self.root.destroy()


if __name__ == "__main__":
    root = tk.Tk()
    root.attributes("-fullscreen", True)
    app = Minesweeper(root)
    root.after(10, app.start)
    root.mainloop()
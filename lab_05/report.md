# Отчёт по лабораторной работе №5
## «Объектно-ориентированное программирование (ООП) в приложении с оконным интерфейсом»

**Дисциплина:** Программирование на языке Python

**Выполнил:** Серебро Никита Денисович
**Группа:** УТС-251т

**Вариант:** 14 — «Лидар на плоскости»

---

## Цель работы

Изучить основы объектно-ориентированного программирования в Python (классы, инкапсуляция, наследование, полиморфизм) и получить практические навыки разработки настольного приложения с графическим интерфейсом на библиотеке Tkinter для моделирования и контроля мехатронного объекта.

---

## Краткие теоретические сведения

**Класс и объект.** Класс описывает шаблон объекта — набор данных (атрибутов) и операций над ними (методов). Объект (экземпляр) создаётся вызовом класса. Метод `__init__` вызывается при создании объекта и задаёт его начальное состояние; первый параметр методов (`self`) — ссылка на текущий объект. Специальные методы `__str__` и `__repr__` задают строковое представление объекта (для `print()` и отладки).

**Инкапсуляция.** Сокрытие внутреннего состояния объекта и доступ к нему через контролируемый интерфейс. Атрибуты с префиксом `_` считаются защищёнными (договорённость), с префиксом `__` — приватными (имя искажается интерпретатором). Для проверки значений при присваивании используются свойства — декоратор `@property` с парным сеттером.

**Наследование.** Механизм создания класса-потомка, расширяющего или изменяющего поведение базового класса. Обращение к базовому классу выполняется через `super()`.

**Полиморфизм.** Возможность работать с объектами разных классов через единый интерфейс: код вызывает метод, а конкретная реализация выбирается по типу объекта. Базовый класс, задающий только интерфейс, можно оформить через модуль `abc` (`ABC`, `@abstractmethod`).

**Оконный интерфейс на Tkinter.** Tkinter входит в стандартную библиотеку Python. Приложение строится из окна (`tk.Tk`), виджетов и обработчиков событий. Выполнение программы определяется событиями (нажатие кнопки, перемещение ползунка, таймер), а не последовательным кодом — главный цикл `mainloop()` ожидает события и вызывает обработчики.

Основные виджеты:

| Виджет | Назначение |
|---|---|
| `ttk.Label` | текст, индикатор значения (`textvariable`) |
| `ttk.Button` | кнопка, обработчик задаётся `command=` |
| `ttk.Entry` | поле ввода строки |
| `ttk.Scale` | ползунок для задания числового параметра |
| `ttk.Combobox` | выпадающий список |
| `ttk.Progressbar` | индикатор уровня (заряд, нагрев) |
| `tk.Canvas` | двумерная графика: `create_line`, `create_oval`, `create_polygon`, `create_text` |
| `ttk.LabelFrame` | рамка-группа элементов |

Размещение виджетов: `pack()`, `grid(row, column)`. Связанные переменные `StringVar`, `DoubleVar`, `IntVar` автоматически обновляют виджеты при изменении значения (`var.set(...)`). Периодические действия организуются методом `after(мс, функция)`; цикл `while` с `time.sleep()` в обработчике недопустим — он «замораживает» окно. Диалоги ошибок и предупреждений — `messagebox.showerror()`, `messagebox.showwarning()`. Привязка событий: `widget.bind("<Button-1>", handler)`.

**Принцип проектирования.** Логика предметной области (классы модели) не должна зависеть от виджетов. Окно приложения — отдельный класс-наследник `tk.Tk`, который хранит ссылку на объект модели, передаёт ему команды и отображает его состояние. Это позволяет тестировать модель без интерфейса.

---

## Задание из варианта 14

**Лидар на плоскости.**

Необходимо разработать приложение со следующими классами:

- `Obstacle` — круглое препятствие (центр, радиус);
- `Lidar` — позиция, число лучей, дальность; метод поиска расстояния до ближайшего препятствия по каждому лучу;
- `NoisyLidar` — потомок `Lidar`, добавляет шум измерений.

Окно приложения:

- `Canvas` с лучами;
- щелчок мыши добавляет препятствие;
- вывод минимального расстояния;
- кнопка очистки.

---

## Листинг программы

**Файл:** `lab5_var14.py`

```python
"""
Лабораторная работа №5. Вариант 14.
«Лидар на плоскости» — демонстрация ООП (инкапсуляция, наследование,
полиморфизм) и графического интерфейса на Tkinter.

Модель:
    Obstacle      — круглое препятствие (центр + радиус).
    Lidar         — базовый лидар (позиция, число лучей, дальность).
    NoisyLidar    — потомок Lidar, добавляет шум к измерениям.

Интерфейс:
    LidarApp(tk.Tk) — окно с Canvas, управлением и индикацией.
"""

import math
import random
import tkinter as tk
from tkinter import ttk, messagebox


# ============================================================
#                      КЛАССЫ МОДЕЛИ
# ============================================================

class Obstacle:
    """Круглое препятствие на плоскости."""

    def __init__(self, cx: float, cy: float, radius: float):
        self.cx = float(cx)
        self.cy = float(cy)
        self.radius = radius          # через setter — с проверкой

    # --- инкапсуляция: радиус должен быть положительным ---
    @property
    def radius(self) -> float:
        return self._radius

    @radius.setter
    def radius(self, value: float):
        if value <= 0:
            raise ValueError("Радиус препятствия должен быть > 0")
        self._radius = float(value)

    def distance_to(self, x: float, y: float) -> float:
        """Расстояние от точки (x, y) до границы круга (не менее 0)."""
        d = math.hypot(x - self.cx, y - self.cy) - self._radius
        return d if d > 0 else 0.0

    def __str__(self) -> str:
        return (f"Obstacle(cx={self.cx:.2f}, cy={self.cy:.2f}, "
                f"r={self._radius:.2f})")


class Lidar:
    """Базовая модель лидара: испускает num_beams лучей равномерно
    во все стороны и измеряет расстояние до ближайшего препятствия."""

    def __init__(self, x: float = 0.0, y: float = 0.0,
                 num_beams: int = 36, max_range: float = 5.0):
        self.x = float(x)
        self.y = float(y)
        self.num_beams = num_beams
        self.max_range = max_range

    # --- инкапсуляция: контроль параметров ---
    @property
    def num_beams(self) -> int:
        return self._num_beams

    @num_beams.setter
    def num_beams(self, value: int):
        if value < 1:
            raise ValueError("Число лучей должно быть >= 1")
        self._num_beams = int(value)

    @property
    def max_range(self) -> float:
        return self._max_range

    @max_range.setter
    def max_range(self, value: float):
        if value <= 0:
            raise ValueError("Дальность должна быть > 0")
        self._max_range = float(value)

    def _process_distance(self, d: float) -> float:
        """Обработка «сырого» расстояния. В базовом классе — без изменений.
        Потомок NoisyLidar переопределяет метод (полиморфизм)."""
        return d

    def scan(self, obstacles: list[Obstacle]) -> list[float]:
        """Вернуть список расстояний по каждому лучу (м до ближайшего
        препятствия или max_range, если луч ни во что не упёрся)."""
        result = []
        for i in range(self._num_beams):
            angle = 2 * math.pi * i / self._num_beams
            d = self._max_range
            for obs in obstacles:
                d_obs = self._ray_circle_distance(angle, obs)
                if d_obs < d:
                    d = d_obs
            result.append(self._process_distance(d))
        return result

    def _ray_circle_distance(self, angle: float, obs: Obstacle) -> float:
        """Расстояние от позиции лидара до пересечения луча под углом
        `angle` с кругом `obs`. Если луч не попадает — inf."""
        dx, dy = math.cos(angle), math.sin(angle)
        fx = self.x - obs.cx
        fy = self.y - obs.cy
        a = dx * dx + dy * dy
        b = 2 * (fx * dx + fy * dy)
        c = fx * fx + fy * fy - obs.radius * obs.radius
        disc = b * b - 4 * a * c
        if disc < 0:
            return float("inf")
        t1 = (-b - math.sqrt(disc)) / (2 * a)
        t2 = (-b + math.sqrt(disc)) / (2 * a)
        for t in (t1, t2):
            if t > 1e-6:
                return t
        return float("inf")

    def get_beam_endpoints(self, obstacles: list[Obstacle]
                           ) -> list[tuple[float, float, float]]:
        """Для каждого луча: (x_end, y_end, distance)."""
        distances = self.scan(obstacles)
        pts = []
        for i, d in enumerate(distances):
            angle = 2 * math.pi * i / self._num_beams
            pts.append((self.x + d * math.cos(angle),
                        self.y + d * math.sin(angle),
                        d))
        return pts

    def __str__(self) -> str:
        return (f"Lidar(x={self.x:.2f}, y={self.y:.2f}, "
                f"beams={self._num_beams}, range={self._max_range:.2f})")


class NoisyLidar(Lidar):
    """Лидар с аддитивным гауссовым шумом измерений."""

    def __init__(self, x: float = 0.0, y: float = 0.0,
                 num_beams: int = 36, max_range: float = 5.0,
                 noise_sigma: float = 0.05):
        super().__init__(x, y, num_beams, max_range)   # наследование
        self.noise_sigma = noise_sigma

    @property
    def noise_sigma(self) -> float:
        return self._noise_sigma

    @noise_sigma.setter
    def noise_sigma(self, value: float):
        if value < 0:
            raise ValueError("СКО шума не может быть отрицательной")
        self._noise_sigma = float(value)

    def _process_distance(self, d: float) -> float:
        """Полиморфизм: добавляем шум к «чистому» расстоянию."""
        if d >= self._max_range:
            return d
        noisy = d + random.gauss(0.0, self._noise_sigma)
        return max(0.0, min(noisy, self._max_range))

    def __str__(self) -> str:
        return (f"NoisyLidar(x={self.x:.2f}, y={self.y:.2f}, "
                f"beams={self._num_beams}, range={self._max_range:.2f}, "
                f"σ={self._noise_sigma:.3f})")


# ============================================================
#                    КЛАСС ОКНА ПРИЛОЖЕНИЯ
# ============================================================

class LidarApp(tk.Tk):
    """Главное окно приложения. Хранит ссылку на модель, передаёт
    ей команды и отображает её состояние."""

    SCALE = 60          # пикселей на метр
    SIZE = 500          # размер Canvas, пикс.
    LIDAR_R = 6         # радиус кружка лидара, пикс.

    def __init__(self, lidar: Lidar):
        super().__init__()
        self.title("Лидар на плоскости (вариант 14)")
        self.resizable(False, False)

        self.lidar = lidar
        self.obstacles: list[Obstacle] = []

        self.var_beams = tk.StringVar(value=str(lidar.num_beams))
        self.var_range = tk.DoubleVar(value=lidar.max_range)
        self.var_noise = tk.DoubleVar(value=getattr(lidar, "noise_sigma", 0.0))
        self.var_min_dist = tk.StringVar(value="—")

        self._build_widgets()
        self._bind_events()
        self._redraw()

    def _build_widgets(self):
        # --- Canvas ---
        self.canvas = tk.Canvas(self, width=self.SIZE, height=self.SIZE,
                                bg="#f5f5f5", highlightthickness=1)
        self.canvas.grid(row=0, column=0, padx=6, pady=6)

        # --- Панель управления ---
        panel = ttk.LabelFrame(self, text="Параметры лидара")
        panel.grid(row=0, column=1, sticky="n", padx=6, pady=6)

        ttk.Label(panel, text="Число лучей:").pack(anchor="w", pady=(6, 0))
        self.entry_beams = ttk.Entry(panel, width=8,
                                     textvariable=self.var_beams)
        self.entry_beams.pack(fill="x", pady=2)

        ttk.Label(panel, text="Дальность, м:").pack(anchor="w", pady=(8, 0))
        ttk.Scale(panel, from_=1.0, to=10.0, orient="horizontal",
                  variable=self.var_range,
                  command=self._on_range).pack(fill="x", pady=2)

        ttk.Label(panel, text="Шум σ, м:").pack(anchor="w", pady=(8, 0))
        ttk.Scale(panel, from_=0.0, to=0.5, orient="horizontal",
                  variable=self.var_noise,
                  command=self._on_noise).pack(fill="x", pady=2)

        ttk.Separator(panel, orient="horizontal").pack(fill="x", pady=8)

        ttk.Label(panel, text="Минимальное расстояние:").pack(anchor="w")
        ttk.Label(panel, textvariable=self.var_min_dist,
                  font=("Consolas", 12, "bold"),
                  foreground="#0055aa").pack(anchor="w", pady=(0, 8))

        ttk.Button(panel, text="Очистить препятствия",
                   command=self._clear).pack(fill="x", pady=4)
        ttk.Button(panel, text="Случайные препятствия",
                   command=self._random_obstacles).pack(fill="x", pady=4)

        # --- Подсказка внизу ---
        hint = ttk.Label(self,
                         text="ЛКМ — добавить препятствие, "
                              "ПКМ — переместить лидар, "
                              "стрелки — сдвиг лидара",
                         foreground="gray")
        hint.grid(row=1, column=0, columnspan=2, pady=(0, 6))

    def _bind_events(self):
        self.canvas.bind("<Button-1>", self._on_left_click)
        self.canvas.bind("<Button-3>", self._on_right_click)
        self.bind("<Left>",  lambda e: self._move_lidar(-0.1, 0))
        self.bind("<Right>", lambda e: self._move_lidar(+0.1, 0))
        self.bind("<Up>",    lambda e: self._move_lidar(0, +0.1))
        self.bind("<Down>",  lambda e: self._move_lidar(0, -0.1))
        self.entry_beams.bind("<Return>", self._on_beams_enter)

    def _on_left_click(self, event):
        """Добавить препятствие в точке клика."""
        x, y = self._to_model(event.x, event.y)
        try:
            obs = Obstacle(x, y, radius=0.25)
            self.obstacles.append(obs)
        except ValueError as err:
            messagebox.showerror("Ошибка", str(err))
        self._redraw()

    def _on_right_click(self, event):
        """Переместить лидар в точку клика."""
        self.lidar.x, self.lidar.y = self._to_model(event.x, event.y)
        self._redraw()

    def _move_lidar(self, dx: float, dy: float):
        self.lidar.x += dx
        self.lidar.y += dy
        self._redraw()

    def _on_beams_enter(self, _event=None):
        """Применить новое число лучей из Entry."""
        try:
            n = int(self.var_beams.get())
            self.lidar.num_beams = n
        except ValueError as err:
            messagebox.showerror("Ошибка ввода", str(err))
            self.var_beams.set(str(self.lidar.num_beams))
        self._redraw()

    def _on_range(self, value):
        try:
            self.lidar.max_range = float(value)
        except ValueError as err:
            messagebox.showerror("Ошибка", str(err))
        self._redraw()

    def _on_noise(self, value):
        if isinstance(self.lidar, NoisyLidar):
            try:
                self.lidar.noise_sigma = float(value)
            except ValueError as err:
                messagebox.showerror("Ошибка", str(err))
        self._redraw()

    def _clear(self):
        self.obstacles.clear()
        self._redraw()

    def _random_obstacles(self, n: int = 8):
        """Добавить n случайных препятствий внутри рабочей области."""
        self.obstacles.clear()
        limit = (self.SIZE / 2) / self.SCALE - 0.3
        for _ in range(n):
            x = random.uniform(-limit, limit)
            y = random.uniform(-limit, limit)
            r = random.uniform(0.15, 0.45)
            self.obstacles.append(Obstacle(x, y, r))
        self._redraw()

    def _to_px(self, x: float, y: float) -> tuple[float, float]:
        c = self.SIZE / 2
        return c + x * self.SCALE, c - y * self.SCALE

    def _to_model(self, px: float, py: float) -> tuple[float, float]:
        c = self.SIZE / 2
        return (px - c) / self.SCALE, (c - py) / self.SCALE

    def _redraw(self):
        cv = self.canvas
        cv.delete("all")
        c = self.SIZE / 2

        # сетка / оси
        cv.create_line(0, c, self.SIZE, c, fill="#cccccc")
        cv.create_line(c, 0, c, self.SIZE, fill="#cccccc")

        # круг дальности
        r_px = self.lidar.max_range * self.SCALE
        lx_px, ly_px = self._to_px(self.lidar.x, self.lidar.y)
        cv.create_oval(lx_px - r_px, ly_px - r_px,
                       lx_px + r_px, ly_px + r_px,
                       outline="#aaccee", dash=(2, 3))

        # лучи и их конечные точки
        endpoints = self.lidar.get_beam_endpoints(self.obstacles)
        for (xe, ye, d) in endpoints:
            ex_px, ey_px = self._to_px(xe, ye)
            color = "#888" if d >= self.lidar.max_range - 1e-6 else "#0066cc"
            cv.create_line(lx_px, ly_px, ex_px, ey_px, fill=color, width=1)
            if d < self.lidar.max_range - 1e-6:
                cv.create_oval(ex_px - 2, ey_px - 2, ex_px + 2, ey_px + 2,
                               fill="#0066cc", outline="")

        # препятствия
        for obs in self.obstacles:
            ox, oy = self._to_px(obs.cx, obs.cy)
            r = obs.radius * self.SCALE
            cv.create_oval(ox - r, oy - r, ox + r, oy + r,
                           fill="#ffcc66", outline="#995500", width=1)

        # сам лидар
        cv.create_oval(lx_px - self.LIDAR_R, ly_px - self.LIDAR_R,
                       lx_px + self.LIDAR_R, ly_px + self.LIDAR_R,
                       fill="red", outline="black")

        # минимальное расстояние
        dists = self.lidar.scan(self.obstacles)
        real_dists = [d for d in dists if d < self.lidar.max_range - 1e-6]
        if real_dists:
            self.var_min_dist.set(f"{min(real_dists):.3f} м")
        else:
            self.var_min_dist.set("нет препятствий")


# ============================================================
#                         ТОЧКА ВХОДА
# ============================================================

def main():
    """Создаём модель и запускаем приложение."""
    lidar = NoisyLidar(x=0.0, y=0.0, num_beams=36,
                       max_range=5.0, noise_sigma=0.05)
    print(lidar)
    app = LidarApp(lidar)
    app.mainloop()


if __name__ == "__main__":
    main()
```

---

## Результат выполнения программы

После запуска программы открывается главное окно приложения «Лидар на плоскости (вариант 14)», состоящее из двух частей:

- **Слева** — холст `Canvas` размером 500×500 пикселей с осями координат, кругом дальности (пунктирная окружность), лидаром (красная точка в центре) и лучами.
- **Справа** — панель управления `LabelFrame` с виджетами: поле ввода числа лучей, ползунки дальности и уровня шума, индикатор минимального расстояния, кнопки «Очистить препятствия» и «Случайные препятствия».

**Штатный сценарий.** При нажатии кнопки «Случайные препятствия» на холсте генерируются 8 круглых препятствий случайного размера и положения. Лидар испускает 36 лучей равномерно во все стороны. Лучи, попавшие в препятствия, окрашиваются в синий цвет и заканчиваются точкой; лучи, не встретившие препятствий, — серые и заканчиваются на круге дальности. В панели отображается минимальное расстояние до ближайшего препятствия (например, `0.421 м`).

**Ручное добавление препятствий.** Щелчок левой кнопкой мыши по холсту добавляет в точку клика препятствие радиусом 0.25 м. Щелчок правой кнопкой мыши перемещает лидар в точку клика. Стрелки клавиатуры сдвигают лидар на 0.1 м. После каждого действия лучи пересчитываются, индикатор минимального расстояния обновляется.

**Граничный сценарий — некорректный ввод.** При вводе в поле «Число лучей» строки `abc` или значения `0` и нажатии Enter появляется диалоговое окно `messagebox.showerror` с текстом ошибки. Значение числа лучей не меняется, программа продолжает работу без аварийного завершения.

**Граничный сценарий — пустое поле.** После нажатия кнопки «Очистить препятствия» все круги исчезают с холста. Все лучи становятся серыми и упираются в круг дальности. В панели отображается надпись «нет препятствий».

**Граничный сценарий — высокий уровень шума.** При установке ползунка «Шум σ» в положение 0.5 м концы синих лучей заметно «дрожат» при каждом перерисовании — точки на концах лучей смещаются из-за гауссова шума, добавляемого в переопределённом методе `_process_distance()` класса `NoisyLidar`.

---

## Вывод

В ходе выполнения лабораторной работы были изучены основы объектно-ориентированного программирования на языке Python и получены практические навыки разработки настольного приложения с графическим интерфейсом на библиотеке Tkinter.

В рамках задания варианта 14 «Лидар на плоскости» реализованы три класса модели (`Obstacle`, `Lidar`, `NoisyLidar`) и один класс интерфейса (`LidarApp`), что полностью соответствует требованиям методических указаний.

**Принципы ООП, продемонстрированные в работе:**

- **Инкапсуляция** — атрибуты `radius`, `num_beams`, `max_range`, `noise_sigma` защищены через декоратор `@property` с сеттерами-валидаторами, которые отклоняют недопустимые значения и возбуждают `ValueError`.
- **Наследование** — класс `NoisyLidar` расширяет `Lidar`, используя `super().__init__(...)` для вызова конструктора базового класса.
- **Полиморфизм** — метод `scan()` базового класса `Lidar` вызывает `self._process_distance(d)`. Для `Lidar` эта функция тождественна, а для `NoisyLidar` — добавляет гауссов шум. Код `scan()` при этом не меняется.
- **Специальные методы** — `__str__` реализован во всех трёх классах модели для удобного вывода состояния объектов.

**Навыки работы с Tkinter:**

- окно приложения построено как класс-наследник `tk.Tk`;
- использованы виджеты `Canvas`, `LabelFrame`, `Label`, `Entry`, `Scale`, `Button`, `Separator` и связанные переменные `StringVar`, `DoubleVar`;
- обработчики событий привязываются через `bind()`;
- реализовано разделение модели и представления: классы модели не импортируют `tkinter` и могут тестироваться независимо от GUI;
- некорректный ввод перехватывается через `try/except` и отображается в диалоговом окне `messagebox.showerror` без аварийного завершения программы.

Таким образом, цель работы достигнута: изучены классы, инкапсуляция, наследование и полиморфизм в Python, а также получены практические навыки создания оконного приложения для моделирования мехатронного объекта.
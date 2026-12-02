# Experiment Manager — лабораторна робота №3

## Description

**Курс:** «Професійний Python». **Студент:** Піхоцький Павло, ФеП-31. Індивідуальний variant: **15**.

**Тема:** Ітератори, генератори та потокова обробка даних.  
**Варіант №15:** потокова обробка результатів наукових експериментів.  
Ця лабораторна продовжує єдиний проєкт після робіт №1 та №2: код попередніх
лабораторних збережений у пакеті `student_manager`, а нові можливості — у `student_manager.lab03`.

Обробка реалізована як lazy-конвеєр:

```text
CSV -> read_lines() -> parse_csv_rows() -> clean_rows()
    -> validate_records() -> normalize_records()
    -> filter_records() -> summarize() / batched() / export_csv()
```

Поля CSV: `experiment_id,name,researcher,parameter,result,date`.
Перевіряється заголовок, коректність ID, дати, числового результату, обов’язкових полів.
Підтримуються вибірка за дослідником і діапазоном значень, статистика, підрахунок помилкових
записів, різниці сусідніх вимірювань, пакетна обробка й експорт у CSV.

Використано власний iterable/iterator, `yield`, `yield from`, generator expressions,
`itertools.count`, `itertools.islice`, `itertools.chain`, `itertools.pairwise` та lazy pipeline.

## Requirements

- Windows 10/11, VS Code, PowerShell;
- Python **3.12** (підтримується Python 3.11+);
- Доступ до pip для встановлення тестового середовища.

## Installation

Відкрийте термінал VS Code **у папці `Lab_03`** (саме тут розташовано `pyproject.toml`):

```powershell
cd "D:\Labs\prof PY\Pikhotskyi_Pavlo_Lab03\Lab_03"
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

Активація `.venv` необов’язкова. Папку `.venv` не додавати до Git.

## Run

Демонстрація лабораторної №3 (з активованим середовищем також `python -m student_manager.lab03.main --mode demo`):

```powershell
.\.venv\Scripts\python.exe -m student_manager.lab03.main --mode demo
```

Вибірка певного дослідника:

```powershell
.\.venv\Scripts\python.exe -m student_manager.lab03.main --mode demo --researcher "Коваль Петро" --min-result 60 --max-result 90 --first 2
```

Порівняння eager/lazy для **10 000 / 100 000 / 500 000** записів, рання зупинка для **1 000 000**:

```powershell
.\.venv\Scripts\python.exe -m student_manager.lab03.main --mode benchmark --sizes 10000 100000 500000 --early-count 1000000
```

У режимі benchmark генеруються тестові CSV у `data/` і результати
`results/lab03_benchmark.csv`, `results/lab03_early_termination.json`.
Розмір вимірювань залежить від ПК; не плутайте результати зі звіту з вимірюваннями на своєму пристрої.

Повторна перевірка 83 оригінальних тестів (саме з папки `Lab_03`):

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Попередні лабораторні модулі також доступні:

```powershell
.\.venv\Scripts\python.exe -m student_manager.main
.\.venv\Scripts\python.exe -m student_manager.lab02.main --mode demo
```

## Project structure

```text
Pikhotskyi_Pavlo_Lab03/         # корінь Git-репозиторію (.git/)
└── Lab_03/                     # уся лабораторна робота
    ├── .gitattributes
    ├── .gitignore
    ├── README.md
    ├── pyproject.toml
    ├── data/
    │   └── experiments_sample.csv
    ├── results/
    │   └── README.md
    ├── report/
    │   └── Pikhotskyi_Pavlo_Lab03.pdf
    ├── src/
    │   └── student_manager/
    │       ├── models.py, services.py, readers.py, main.py
    │       ├── lab02/          # попередня лабораторна
    │       └── lab03/          # ітератори, конвеєр, аналітика, benchmark
    └── tests/
```

Основні модулі `lab03/`:

- `models.py` — модель запису та лічильники валідації;
- `readers.py` — поступове читання кількох CSV;
- `iterators.py` — власний ітератор;
- `pipeline.py` — збирання потокового конвеєра;
- `filters.py` та `transformations.py` — фільтрування, перевірка, нормалізація;
- `analytics.py` — агрегування й різниці сусідніх результатів;
- `batches.py` — пакетна обробка;
- `generate_data.py` та `benchmark.py` — великі набори та вимірювання;
- `export.py` — потокове збереження результатів;
- `main.py` — CLI, вибір режиму й аргументів.

## Author

**Піхоцький Павло**, група **ФеП-31**.  
**Викладач:** Свелеба Сергій Андрійович.  
**Варіант:** №15 — облік і потокова обробка результатів наукових експериментів.

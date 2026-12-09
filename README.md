# Tic Tac Toe — Python CLI Game

Консольная игра «Крестики-нолики» для двух игроков на одном компьютере.

## Требования
- Python 3.8 или новее (проверено на Python 3.12.11).
- Только стандартная библиотека, дополнительные пакеты не нужны.

Проверка версии: `python3 --version`.

## Установка
Распакуйте архив и перейдите в каталог `tictactoe_python-main`:

```bash
cd tictactoe_python-main
```

Либо клонируйте репозиторий:

```bash
git clone https://github.com/ERYXGF/tictactoe_python.git
cd tictactoe_python
```

## Запуск
macOS/Linux: `python3 main.py`  
Windows: `py main.py`

## Правила игры
1. Первый игрок выбирает `X` или `O`, второй получает другой символ.
2. Игроки по очереди вводят номер свободной клетки от 1 до 9.
3. Побеждает тот, кто первым составит линию из трёх символов по горизонтали, вертикали или диагонали.
4. Если все клетки заняты и победителя нет, объявляется ничья.
5. После партии `Y`/`yes` начинает новую игру, `N`/`no` завершает программу.

## Структура проекта
```text
tictactoe_python-main/
├── main.py
├── tictactoe.py
├── README.md
├── docs/ (installation.md, gameplay.md, troubleshooting.md, testing.md)
└── tests/test_tictactoe.py
```

## Возможные проблемы
- `python3` не найден: установите Python 3 и добавьте его в PATH; Windows: `py main.py`.
- `main.py` не найден: перейдите в каталог проекта.
- При выборе символа введите `X` или `O`.
- Для хода введите число 1–9 и выберите незанятую клетку.

## Тесты
`python3 -m unittest discover -s tests -v`

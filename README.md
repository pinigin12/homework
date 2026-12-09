# Tic Tac Toe — Python CLI Game

Консольная игра «Крестики-нолики» для двух игроков на одном компьютере.

## Требования

- Python 3.8 или новее.
- Дополнительные библиотеки не требуются: используется только стандартная библиотека Python.

Проверить установленную версию Python:

```bash
python3 --version
```

В Windows:

```powershell
py --version
```

## Установка исправленной версии

**Важно:** для получения исправленной программы используйте архив `tictactoe_python_corrected.zip`, приложенный к этому проекту. Не устанавливайте проект командой `git clone` из исходного репозитория: там может находиться неисправленная версия.

1. Скачайте `tictactoe_python_corrected.zip`.
2. Распакуйте архив.
3. Откройте терминал в распакованной папке `tictactoe_python-main`.

Пример для macOS/Linux, если архив находится в папке Downloads:

```bash
cd ~/Downloads
unzip tictactoe_python_corrected.zip
cd tictactoe_python-main
```

В Windows распакуйте ZIP через Проводник, затем откройте терминал в папке `tictactoe_python-main`.

## Запуск

macOS/Linux:

```bash
python3 main.py
```

Windows:

```powershell
py main.py
```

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
├── docs/
│   ├── installation.md
│   ├── gameplay.md
│   ├── troubleshooting.md
│   └── testing.md
└── tests/
    └── test_tictactoe.py
```

## Возможные проблемы

- **`python3` не найден:** установите Python 3 и добавьте его в PATH. В Windows используйте `py main.py`.
- **`main.py` не найден:** убедитесь, что терминал открыт в папке `tictactoe_python-main`.
- **Неверный символ:** при выборе символа введите `X` или `O`.
- **Некорректный номер клетки:** введите целое число от 1 до 9.
- **Клетка уже занята:** выберите другую свободную клетку.

## Запуск тестов

Из корневой папки проекта выполните:

```bash
python3 -m unittest discover -s tests -v
```

В Windows:

```powershell
py -m unittest discover -s tests -v
```

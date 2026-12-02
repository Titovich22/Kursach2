# Вариант 71 — модуль планирования БДДС

Интеграция в учебный REST-сервер [mal-corp/rest-c](https://github.com/mal-corp/rest-c), исходный коммит `ecd9a1734ce8bc9ba4f27c028f2a1679d1aed6f4`. C++17, cpp-httplib, SQLite, CMake. Сохранены исходные маршруты, интерфейс и демонстрационный модуль.

## Сборка (Linux)

```bash
sudo apt install build-essential cmake libsqlite3-dev
cmake -S . -B build
cmake --build build --config Release
ctest --test-dir build --output-on-failure
./build/rest_server
```

Запускать из корня проекта. На Windows — CMake, компилятор C++17 и sqlite3.dll (или winsqlite3.dll); `build\\Release\\rest_server.exe` для Visual Studio. Открыть http://localhost:8080/. Учебные логины user1, admin1, owner1; пароль равен логину. Не выставлять сервер с учебными паролями в Интернет; доступ из локальной сети для демонстрации предусмотрен исходным шаблоном.

## Вариант 71

Модуль `src/modules/individual/variant_mine.hpp` реализует Input, Output, parse, validate, calculate, to_json на стандартном C++17. Поля: operating_inflows, operating_outflows, investing_inflows, investing_outflows, opening_balance. Первое, второе и четвёртое — от 0 до 10^12, третье и пятое — от -10^12 до 10^12.

ЧДП = A-B+C-D; конечное сальдо = E+ЧДП; коэффициент = (A+C)/(B+D), при нулевых платежах не определён. Ликвидность: deficit, zero_balance, surplus — по знаку отображаемого сальдо с точностью до двух десятичных знаков. Отрицательный ноль не выводится. Коэффициент рассчитывается в long double; если он не представим конечным числом на данной платформе, выводится «вне диапазона». Для примеров задания пересчитанные результаты: 300000/350000/1.75 и 300000/400000/1.30. Они отличаются от исходных примеров; первый исходный пример также нарушает равенство 50000+150000=200000 (указано 250000). Выбранная модель требует согласования с преподавателем.

POST /api/v1.1/works/calc-individual, GET /api/v1.1/works/history-individual, GET /api/v1.1/admin/run-tests-individual (admin/owner). 20 модульных тестов в variant_tests.hpp; системный блок тестов сохранён.

## Проверка

В браузере выполните вход, расчёт БДДС, историю и автотесты под admin1. Под user1 автотесты должны вернуть 403. Без токена — 401. Невалидный расчёт — 400 с текстом ошибки. Исходное ТЗ в src/modules/individual/README.md. Расчётное ядро проверено отдельной компиляцией GCC C++17: 20/20 групп тестов, включая дробное сальдо и сверхмалые платежи. Полная сборка и проверка REST-сервера в данной среде не подтверждены. См. `docs/verification.md`.

# ДЗ 5. Свой инструмент для ассистента

[Отчёт](report.md) · [Код](starter/) · [Условие](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/main/2026/amcs/year_1/hw_5)

Функция `lookup_club_room` ищет в `schedule.json` клуб с указанным `club_id`.
Регистр важен. Например, для `orbit` вернётся `Б-204`, а для `ORBIT` — `Клуб не найден`.

## Запуск в Docker

```bash
cd starter
docker build -t hw_5 .
docker run -d --rm --name hw_5 -p 127.0.0.1:8000:8000 hw_5
```

Адрес сервера — `http://127.0.0.1:8000/mcp`. Для остановки выполни `docker stop hw_5`.

## Тесты

В папке `starter` выполни `python3 -m unittest discover -s tests -v`.

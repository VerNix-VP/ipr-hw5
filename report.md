# Отчет по ДЗ 5

Я выполнил задания на **10 баллов**. Для локального запуска использовал Python 3.14.

## 4. Готовый инструмент на localhost

Сначала запустил сервер из папки `starter` в отдельном терминале.

```bash
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

### `initialize`

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"8.14.1"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

Сервер подтвердил версию протокола `2025-11-25`.

### `notifications/initialized`

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
content-length: 0
```

Сервер принял уведомление. Тело ответа пустое.

### `tools/list`

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

### `tools/call`

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

В `inputSchema` инструмента `ping` поле `properties` пустое, поэтому в вызове передается `"arguments":{}`.

## 6. Поиск аудитории на localhost

В [tools.py](starter/tools.py) я перебираю клубы в расписании. Если `club_id` совпадает, возвращаю `room`. Если совпадений нет, возвращаю строку `Клуб не найден`. В [server.py](starter/server.py) зарегистрировал функцию рядом с `ping`.

### Тесты

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Список инструментов после регистрации

После перезапуска сервера я повторил запросы `initialize`, `notifications/initialized` и `tools/list` из раздела 4.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

### Вызов для `orbit`

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

### Вызов для `ORBIT`

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

## 8. Запуск в Docker

Собрал образ из [Dockerfile](starter/Dockerfile) и запустил контейнер на своём Mac через Docker Desktop. Порт 8000 доступен только на моём компьютере.

```bash
cd starter
docker build -t hw_5 .
docker run -d --rm --name hw_5 -p 127.0.0.1:8000:8000 hw_5
docker ps --filter 'name=^/hw_5$'
```

Повторил запросы из первых двух разделов. В списке инструментов есть `ping` и `lookup_club_room`. Для `orbit` получил `Б-204`, для `ORBIT` — `Клуб не найден`. В обоих случаях `isError` равен `false`.

![Контейнер hw_5, список инструментов и результаты вызовов](8_docker.png)

## 10. Вопрос ассистенту

В приложении Codex на Mac добавил MCP-сервер `hw_5`. Выбрал Streamable HTTP и указал адрес `http://127.0.0.1:8000/mcp`.

> Где встречается клуб с идентификатором orbit? Проверь через MCP.

Codex вызвал `lookup_club_room` и ответил, что клуб встречается в аудитории Б-204. В раскрытом вызове виден только результат, поэтому я попросил Codex показать аргументы этого же вызова из локального журнала.

| Данные вызова | Значение |
|---|---|
| Время (UTC) | `2026-12-20T20:40:19.161Z` |
| Имя инструмента в Codex | `mcp__hw_5__lookup_club_room` |
| Аргументы | `{"club_id":"orbit"}` |
| Результат | `Б-204` |

![Вопрос, вызов инструмента, ответ и данные вызова из журнала по сообщению Codex](10_mcp.png)

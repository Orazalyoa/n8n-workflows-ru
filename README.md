# Коллекция воркфлоу n8n

<div align="center">

![n8n Workflows](https://img.shields.io/badge/n8n-Workflows-orange?style=for-the-badge&logo=n8n)
![Workflows](https://img.shields.io/badge/Воркфлоу-4343+-blue?style=for-the-badge)
![Integrations](https://img.shields.io/badge/Интеграции-365+-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

### Самая большая коллекция готовых автоматизаций для n8n на русском

Автор и сопровождающий: **Orazaly** · **[Документация](#документация)** · **[Участие в проекте](#участие-в-проекте)** · **[Лицензия](#лицензия)**

</div>

---

## Возможности

<table>
<tr>
<td width="50%">

### В цифрах
- **4 343** готовых воркфлоу
- **365** уникальных интеграций
- **29 445** нод
- **15** категорий
- **100%** успешного импорта

</td>
<td width="50%">

### Производительность
- **< 100 мс** на поиск
- **< 50 МБ** памяти
- В **700 раз** меньше первой версии
- В **10 раз** быстрее загрузка
- В **40 раз** меньше RAM

</td>
</tr>
</table>

### Что умеет веб-интерфейс
- **Умный поиск** — мгновенно находит нужный воркфлоу
- **15+ категорий** — удобная навигация по задачам
- **Адаптивный дизайн** — работает на любом устройстве
- **Скачивание в один клик** — получайте JSON сразу
- **Тёмная и светлая тема**

---

## Локальная установка

### Требования
- Python 3.9+
- pip
- 100 МБ свободного места

### Быстрый старт
```bash
# Клонируйте репозиторий
git clone https://github.com/Orazalyoa/n8n-workflows-ru.git
cd n8n-workflows-ru

# Установите зависимости
pip install -r requirements.txt

# Запустите сервер
python run.py

# Откройте в браузере
# http://localhost:8000
```

### Запуск в Docker
```bash
docker build -t n8n-workflows .
docker run -p 8000:8000 n8n-workflows
```

---

## Документация

### API

| Эндпоинт | Метод | Описание |
|----------|-------|----------|
| `/` | GET | Веб-интерфейс |
| `/api/search` | GET | Поиск воркфлоу |
| `/api/stats` | GET | Статистика репозитория |
| `/api/workflow/{id}` | GET | JSON воркфлоу |
| `/api/categories` | GET | Список категорий |
| `/api/export` | GET | Экспорт воркфлоу |

### Поиск
- **Полнотекстовый поиск** по названиям, описаниям и нодам
- **Фильтр по категориям** (маркетинг, продажи, DevOps и др.)
- **Фильтр по сложности** (низкая, средняя, высокая)
- **Фильтр по триггеру** (Webhook, расписание, ручной запуск и др.)
- **Фильтр по сервисам** (365+ интеграций)

---

## Архитектура

```mermaid
graph LR
    A[Пользователь] --> B[Веб-интерфейс]
    B --> C[FastAPI сервер]
    C --> D[SQLite FTS5]
    D --> E[База воркфлоу]
    C --> F[Статические файлы]
    F --> G[JSON воркфлоу]
```

### Технологии
- **Бэкенд**: Python, FastAPI, SQLite + FTS5
- **Фронтенд**: Vanilla JS, Tailwind CSS
- **База данных**: SQLite с полнотекстовым поиском
- **Деплой**: Docker, GitHub Actions, GitHub Pages
- **Безопасность**: сканирование Trivy, защита CORS, валидация ввода

---

## Структура репозитория

```
n8n-workflows/
├── workflows/           # 4 343 JSON-файла воркфлоу
│   └── [категория]/    # Сгруппированы по интеграциям
├── docs/               # Сайт GitHub Pages
├── src/                # Исходный код Python
├── scripts/            # Утилиты
├── api_server.py       # Приложение FastAPI
├── run.py              # Запуск сервера
├── workflow_db.py      # Работа с базой
└── requirements.txt    # Зависимости Python
```

---

## Участие в проекте

Буду рад вашему вкладу:
- **Сообщайте об ошибках** через [Issues](https://github.com/Orazalyoa/n8n-workflows-ru/issues)
- **Улучшайте документацию**
- **Присылайте исправления воркфлоу**
- **Ставьте звезду репозиторию** ⭐

```bash
git clone https://github.com/ВАШ_НИК/n8n-workflows-ru.git
git checkout -b feature/new-feature
python run.py --debug
git commit -m "feat: новая функция"
git push origin feature/new-feature
# Откройте Pull Request
```

---

## Безопасность
- Защита от path traversal
- Валидация и очистка ввода
- Защита CORS
- Ограничение частоты запросов
- Усиленная безопасность Docker, запуск не от root
- Регулярное сканирование уязвимостей

---

## Лицензия

Проект распространяется под лицензией MIT — см. файл [LICENSE](LICENSE).
Основан на [zie619/n8n-workflows](https://github.com/zie619/n8n-workflows).

---

<div align="center">

![GitHub stars](https://img.shields.io/github/stars/Orazalyoa/n8n-workflows-ru?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/Orazalyoa/n8n-workflows-ru)

**Поставьте звезду, если проект оказался полезным!**

Сделано с ❤️ — **Orazaly**

</div>

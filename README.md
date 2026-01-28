# RAG Ассистент

Проект реализует систему Retrieval-Augmented Generation (RAG) с поддержкой двух провайдеров LLM: **OpenAI API** и **GigaChat API** от Сбера.

## 📋 Описание

RAG (Retrieval-Augmented Generation) - это подход к генерации текста, который объединяет поиск информации из базы знаний с генерацией ответов языковой моделью. Проект включает:

- **Векторное хранилище** на базе ChromaDB для семантического поиска документов
- **Кеширование** ответов для оптимизации производительности
- **Два режима работы**: с OpenAI API и GigaChat API
- **Оценку качества** через RAGAS метрики

## 🏗️ Архитектура

Проект состоит из двух основных модулей:

### `assistant_api/` - Режим OpenAI API
- Использует OpenAI API для генерации ответов
- Использует OpenAI Embeddings для векторизации документов
- Поддерживает оценку качества через RAGAS

### `assistant_giga/` - Режим GigaChat API
- Использует GigaChat API от Сбера для генерации ответов
- Использует GigaChat Embeddings для векторизации
- Полная интеграция с российской экосистемой

## 🚀 Быстрый старт

### Требования

- Python 3.11+
- Виртуальное окружение (рекомендуется)

### Установка

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd per08
```

2. Создайте виртуальное окружение:
```bash
python -m venv venv
```

3. Активируйте виртуальное окружение:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/Mac:**
```bash
source venv/bin/activate
```

4. Установите зависимости:
```bash
pip install -r requirements.txt
```

5. Создайте файл `.env` в корне проекта на основе `env.example`:

**Для OpenAI API:**
```env
OPENAI_API_KEY=your-openai-api-key
```

**Для GigaChat API:**
```env
# Вариант 1: Использование готового auth key
GIGACHAT_AUTH_KEY=your-base64-auth-key

# Вариант 2: Использование CLIENT_ID и CLIENT_SECRET
CLIENT_ID=your-client-id
CLIENT_SECRET=your-client-secret

# Опционально (генерируется автоматически, если не указан)
GIGACHAT_RQUID=your-rquid
```

## 📖 Использование

### Режим OpenAI API

Запустите консольное приложение:
```bash
cd assistant_api
python app.py
```

### Режим GigaChat API

Запустите консольное приложение:
```bash
cd assistant_giga
python app.py
```

### Команды в консольном приложении

- Введите ваш вопрос для получения ответа
- `stats` - просмотр статистики системы
- `clear` - очистка кеша
- `exit` или `quit` - выход из приложения

## 📁 Структура проекта

```
per08/
├── assistant_api/          # Модуль для OpenAI API
│   ├── app.py              # Консольное приложение
│   ├── rag_pipeline.py     # Основной RAG pipeline
│   ├── vector_store.py     # Векторное хранилище (ChromaDB)
│   ├── cache.py            # Кеширование ответов
│   ├── evaluate_ragas.py   # Оценка качества через RAGAS
│   └── data/
│       └── docs.txt        # Документы для индексации
│
├── assistant_giga/         # Модуль для GigaChat API
│   ├── app.py              # Консольное приложение
│   ├── gigachat_client.py  # Клиент для GigaChat API
│   ├── rag_pipeline.py     # Основной RAG pipeline
│   ├── vector_store.py     # Векторное хранилище
│   ├── cache.py            # Кеширование ответов
│   └── data/
│       └── docs.txt        # Документы для индексации
│
├── requirements.txt        # Зависимости проекта
├── env.example            # Пример файла с переменными окружения
├── .gitignore             # Исключения для Git
├── .gitattributes         # Настройки обработки окончаний строк
├── LICENSE                # Лицензия MIT
└── README.md              # Документация проекта
```

## 🔧 Компоненты системы

### VectorStore
Векторное хранилище на базе ChromaDB для семантического поиска документов. Автоматически создает embeddings и индексирует документы.

### RAGCache
Система кеширования ответов на основе SQLite. Сохраняет результаты запросов для быстрого доступа к повторяющимся вопросам.

### RAGPipeline
Основной pipeline, который объединяет:
1. Проверку кеша
2. Поиск релевантных документов
3. Формирование промпта с контекстом
4. Генерацию ответа через LLM
5. Сохранение в кеш

### GigaChatClient
Клиент для работы с GigaChat API, включающий:
- Автоматическое управление OAuth токенами
- Поддержку авторизации через CLIENT_ID/CLIENT_SECRET или готовый AUTH_KEY
- Автоматическую генерацию RQUID (если не указан)

## 📊 Оценка качества (RAGAS)

Для оценки качества RAG системы используется библиотека RAGAS. Запустите оценку:

```bash
cd assistant_api
python evaluate_ragas.py
```

Метрики RAGAS включают:
- **Faithfulness** - точность ответа относительно контекста
- **Answer Relevance** - релевантность ответа вопросу
- **Context Precision** - точность выбранного контекста
- **Context Recall** - полнота контекста

## 🔐 Безопасность

⚠️ **Важно**: Никогда не коммитьте файл `.env` в репозиторий! Он содержит секретные ключи API.

Файл `.env` уже добавлен в `.gitignore` для вашей безопасности.

## 🛠️ Разработка

### Добавление новых документов

Поместите текстовые документы в файл `data/docs.txt` в соответствующей директории (`assistant_api/data/` или `assistant_giga/data/`). Документы должны быть разделены пустыми строками.

### Настройка параметров

Вы можете настроить параметры RAG pipeline в файлах `rag_pipeline.py`:
- `top_k` - количество релевантных документов для контекста
- `temperature` - температура генерации ответов
- `max_tokens` - максимальная длина ответа

## 📝 Лицензия

MIT License - см. файл [LICENSE](LICENSE) для деталей.

## 🤝 Вклад в проект

Приветствуются любые улучшения! Подробные инструкции см. в [CONTRIBUTING.md](CONTRIBUTING.md).

Кратко:
1. Создайте форк проекта
2. Создайте ветку для новой функции (`git checkout -b feature/AmazingFeature`)
3. Закоммитьте изменения (`git commit -m 'Add some AmazingFeature'`)
4. Запушьте в ветку (`git push origin feature/AmazingFeature`)
5. Откройте Pull Request

## 📧 Контакты

Если у вас есть вопросы или предложения, создайте Issue в репозитории.

## 🙏 Благодарности

- [OpenAI](https://openai.com/) за API
- [GigaChat](https://developers.sber.ru/gigachat) за российский LLM API
- [ChromaDB](https://www.trychroma.com/) за векторное хранилище
- [RAGAS](https://github.com/explodinggradients/ragas) за метрики оценки качества

---

**Приятного использования! 🚀**

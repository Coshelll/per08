# Инструкция по загрузке проекта на GitHub

## Быстрый старт

### 1. Создание репозитория на GitHub

1. Войдите в ваш аккаунт GitHub
2. Нажмите кнопку "+" в правом верхнем углу
3. Выберите "New repository"
4. Заполните:
   - **Repository name**: `rag-assistant` (или другое имя)
   - **Description**: "RAG система с поддержкой OpenAI и GigaChat API"
   - **Visibility**: Public или Private
   - **НЕ** добавляйте README, .gitignore или LICENSE (они уже есть)
5. Нажмите "Create repository"

### 2. Инициализация Git в проекте

```bash
# Перейдите в директорию проекта
cd per08

# Инициализируйте Git репозиторий (если еще не инициализирован)
git init

# Настройте обработку окончаний строк (опционально, но рекомендуется)
git config core.autocrlf false
git config core.eol lf

# Нормализуйте окончания строк в существующих файлах
git add --renormalize .

# Добавьте все файлы
git add .

# Создайте первый коммит
git commit -m "Initial commit: RAG Assistant with OpenAI and GigaChat support"
```

**Примечание:** Файл `.gitattributes` уже настроен для правильной обработки окончаний строк. Предупреждения о замене LF на CRLF можно игнорировать или выполнить нормализацию командой выше.

### 3. Подключение к удаленному репозиторию

```bash
# Добавьте удаленный репозиторий (замените YOUR_USERNAME на ваш username)
git remote add origin https://github.com/YOUR_USERNAME/rag-assistant.git

# Проверьте подключение
git remote -v
```

### 4. Отправка кода на GitHub

```bash
# Отправьте код в основную ветку
git branch -M main
git push -u origin main
```

## Проверка перед загрузкой

Убедитесь, что следующие файлы **НЕ** будут загружены (они в .gitignore):

- ✅ `.env` - файл с секретными ключами
- ✅ `venv/` - виртуальное окружение
- ✅ `*.db` - базы данных
- ✅ `chroma_db/` - векторное хранилище
- ✅ `__pycache__/` - кеш Python

Проверьте статус:
```bash
git status
```

## Обновление репозитория

После внесения изменений:

```bash
# Проверьте изменения
git status

# Добавьте измененные файлы
git add .

# Создайте коммит
git commit -m "Описание ваших изменений"

# Отправьте на GitHub
git push origin main
```

## Настройка репозитория на GitHub

После загрузки кода:

1. **Добавьте описание** в настройках репозитория
2. **Добавьте теги** (topics): `rag`, `openai`, `gigachat`, `chromadb`, `python`, `nlp`
3. **Настройте ветку по умолчанию** (Settings → Branches → Default branch)
4. **Включите Issues** (Settings → Features → Issues)
5. **Добавьте шаблоны** (опционально):
   - Issue template
   - Pull Request template

## Полезные команды Git

```bash
# Просмотр истории коммитов
git log --oneline

# Просмотр изменений
git diff

# Отмена изменений в файле
git checkout -- filename

# Создание новой ветки
git checkout -b feature/new-feature

# Переключение между ветками
git checkout main

# Слияние веток
git merge feature/new-feature
```

## Настройка окончаний строк

Если вы видите предупреждения о замене LF на CRLF:

```bash
# Нормализуйте окончания строк в репозитории
git add --renormalize .

# Или настройте Git для автоматической конвертации
git config core.autocrlf true
```

Файл `.gitattributes` уже настроен для правильной обработки окончаний строк.

## Troubleshooting

### Ошибка: "remote origin already exists"

```bash
# Удалите существующий remote
git remote remove origin

# Добавьте заново
git remote add origin https://github.com/YOUR_USERNAME/rag-assistant.git
```

### Ошибка: "failed to push some refs"

```bash
# Получите изменения с GitHub
git pull origin main --rebase

# Попробуйте снова
git push origin main
```

### Отмена последнего коммита (если еще не запушен)

```bash
git reset --soft HEAD~1
```

## Дополнительные ресурсы

- [GitHub Docs](https://docs.github.com/)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

**Готово!** Ваш проект теперь на GitHub 🎉


<%*
const folder = tp.file.folder(true);
const currentTitle = tp.file.title;

const existing = app.vault.getMarkdownFiles()
  .filter(file =>
    file.parent.path === folder &&
    file.path !== tp.file.path(true)
  )
  .map(file => file.basename.match(/^(\d+)\./))
  .filter(Boolean)
  .map(match => Number(match[1]));

const next = String(Math.max(0, ...existing) + 1).padStart(2, "0");
const newTitle = `${next}. ${currentTitle}`;

await tp.file.rename(newTitle);

tR += `# 🟠💻 ${newTitle}`;
%>

---
date: <% tp.date.now("YYYY-MM-DD") %>
---

> [!abstract|blue] HTML • ОСНОВИ
> **НИВО:** Начинаещ

## 📖 Въведение

Кратко въведение в темата на лекцията.

> [!info] Важно
> Основна информация, която трябва да бъде запомнена.

> [!warning] Задължително да се знае
> Ключови знания, които трябва да бъдат усвоени.

> [!tip] Обърни внимание
> Полезни уточнения, особености и често допускани грешки.

## 💻 Код

Описание на примера:

```html
<!-- Напиши своя код тук -->
```

## 📝 Обобщение

- Основна точка
- Важна информация
- Най-важното от лекцията

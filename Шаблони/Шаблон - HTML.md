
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
const topic = currentTitle.replace(/^\d+\.\s*/, "");

await tp.file.rename(newTitle);

tR += `# 💻 ${newTitle}`;
%>

---
date: <% tp.date.now("YYYY-MM-DD") %>
---

<div class="lesson-cards">
  <div class="lesson-card course">
    <div class="lesson-card-label">УЧЕБЕН КУРС</div>
    <div class="lesson-card-value">СЪЗДАВАНЕ НА АДАПТИВНИ УЕБСАЙТОВЕ С HTML И CSS</div>
  </div>

  <div class="lesson-card topic">
    <div class="lesson-card-label">ТЕМА</div>
    <div class="lesson-card-value"><% topic %></div>
  </div>

  <div class="lesson-card level">
    <div class="lesson-card-label">НИВО</div>
    <div class="lesson-card-value">НАЧИНАЕЩ</div>
  </div>
</div>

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

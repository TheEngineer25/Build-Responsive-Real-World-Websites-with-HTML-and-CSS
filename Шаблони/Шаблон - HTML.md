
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
    <div class="lesson-card-icon">
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="M22 10v6M2 10l10-5 10 5-10 5-10-5Z"/>
        <path d="M6 12v5c3 3 9 3 12 0v-5"/>
      </svg>
    </div>
    <div class="lesson-card-label">УЧЕБЕН КУРС</div>
    <div class="lesson-card-value">СЪЗДАВАНЕ НА АДАПТИВНИ УЕБСАЙТОВЕ С HTML И CSS</div>
  </div>

  <div class="lesson-card topic">
    <div class="lesson-card-icon">
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/>
        <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2Z"/>
      </svg>
    </div>
    <div class="lesson-card-label">ТЕМА</div>
    <div class="lesson-card-value"><% topic %></div>
  </div>

  <div class="lesson-card level">
    <div class="lesson-card-icon">
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="M3 3v18h18"/>
        <path d="M18 17V9"/>
        <path d="M13 17V5"/>
        <path d="M8 17v-3"/>
      </svg>
    </div>
    <div class="lesson-card-label">НИВО</div>
    <div class="lesson-card-value">НАЧИНАЕЩ</div>
  </div>

</div>

## 📖 Въведение

Кратко въведение в темата на лекцията.

### Важно

> [!info]
> Основна информация, която трябва да бъде запомнена.

### Задължително да се знае

> [!warning]
> Ключови знания, които трябва да бъдат усвоени.

### Обърни внимание

> [!tip]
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

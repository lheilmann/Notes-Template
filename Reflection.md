## My Strengths

- 

## My Weaknesses

- 

## Queries
### Learnings

```dataviewjs
const tag = "#learning";
const excluded = ["Reflection.md", "Tags.md"];
const results = [];

for (const page of dv.pages()) {
    if (excluded.some(f => page.file.path.endsWith(f))) continue;
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) continue;
    const content = await app.vault.read(file);
    const lines = content.split("\n");
    for (const line of lines) {
        if (line.includes(tag)) {
            const clean = line.replace(/^[-*]\s+/, "").replace(/#\w[\w/]*/g, "").trim();
            results.push({ text: clean, link: page.file.link });
        }
    }
}

dv.list(results.map(r => `${r.text} — ${r.link}`));
```

## Decisions

```dataviewjs
const tag = "#decision";
const excluded = ["Reflection.md", "Tags.md"];
const results = [];

for (const page of dv.pages()) {
    if (excluded.some(f => page.file.path.endsWith(f))) continue;
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) continue;
    const content = await app.vault.read(file);
    const lines = content.split("\n");
    for (const line of lines) {
        if (line.includes(tag)) {
            const clean = line.replace(/^[-*]\s+/, "").replace(/#\w[\w/]*/g, "").trim();
            results.push({ text: clean, link: page.file.link });
        }
    }
}

dv.list(results.map(r => `${r.text} — ${r.link}`));
```

## Feedback

```dataviewjs
const tag = "#feedback";
const excluded = ["Reflection.md", "Tags.md"];
const results = [];

for (const page of dv.pages()) {
    if (excluded.some(f => page.file.path.endsWith(f))) continue;
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) continue;
    const content = await app.vault.read(file);
    const lines = content.split("\n");
    for (const line of lines) {
        if (line.includes(tag)) {
            const clean = line.replace(/^[-*]\s+/, "").replace(/#\w[\w/]*/g, "").trim();
            results.push({ text: clean, link: page.file.link });
        }
    }
}

dv.list(results.map(r => `${r.text} — ${r.link}`));
```

## Patterns

```dataviewjs
const tag = "#pattern";
const excluded = ["Reflection.md", "Tags.md"];
const results = [];

for (const page of dv.pages()) {
    if (excluded.some(f => page.file.path.endsWith(f))) continue;
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) continue;
    const content = await app.vault.read(file);
    const lines = content.split("\n");
    for (const line of lines) {
        if (line.includes(tag)) {
            const clean = line.replace(/^[-*]\s+/, "").replace(/#\w[\w/]*/g, "").trim();
            results.push({ text: clean, link: page.file.link });
        }
    }
}

dv.list(results.map(r => `${r.text} — ${r.link}`));
```

## Mistakes

```dataviewjs
const tag = "#mistake";
const excluded = ["Reflection.md", "Tags.md"];
const results = [];

for (const page of dv.pages()) {
    if (excluded.some(f => page.file.path.endsWith(f))) continue;
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) continue;
    const content = await app.vault.read(file);
    const lines = content.split("\n");
    for (const line of lines) {
        if (line.includes(tag)) {
            const clean = line.replace(/^[-*]\s+/, "").replace(/#\w[\w/]*/g, "").trim();
            results.push({ text: clean, link: page.file.link });
        }
    }
}

dv.list(results.map(r => `${r.text} — ${r.link}`));
```

## Principles

```dataviewjs
const tag = "#principle";
const excluded = ["Reflection.md", "Tags.md"];
const results = [];

for (const page of dv.pages()) {
    if (excluded.some(f => page.file.path.endsWith(f))) continue;
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) continue;
    const content = await app.vault.read(file);
    const lines = content.split("\n");
    for (const line of lines) {
        if (line.includes(tag)) {
            const clean = line.replace(/^[-*]\s+/, "").replace(/#\w[\w/]*/g, "").trim();
            results.push({ text: clean, link: page.file.link });
        }
    }
}

dv.list(results.map(r => `${r.text} — ${r.link}`));
```


```dataviewjs
let string = "";
let excludeFolder = "Overview"

for (let group of dv.pages().filter(p => !p.file.folder.includes(excludeFolder)).groupBy(p => p.file.folder)){

    string = String(group.rows.file.folder[0]);
    if (string == "") string = "Root";

    dv.table([string, "Modified"],
        group.rows
        .map(k => [k.file.link, k.file.mtime]))
    }
```












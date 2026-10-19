---
cssclasses:
  - full-width
---

```dataview
table Date, join(tags, " ") as "Tags"
from #ML
where Date AND link
sort file.name asc
```
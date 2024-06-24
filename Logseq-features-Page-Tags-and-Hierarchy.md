# Organizing Pages in Logseq: Tags and Hierarchies

Logseq offers features like Page Tags and Hierarchy to help you organize your pages into groups, making information easier to manage and find.

---

## Page Tags

Page Tags are a way to assign keywords or categories to each page, complementing page names and making it easier to organize your pages by projects, categories, priorities, and more.

### Example:
```
tags:: [[Page A]], [[Page B]]
```

### Benefits:
- Simplifies organization
- Improves query search accuracy by allowing you to specify page tags

### How to Add Page Tags

1. Open any page and create page properties to add tags.
2. Select the first block of that page.
3. Type `::` at the beginning, and a suggestion list will appear.
4. Select `tags` to specify page tags. This creates a page tag property, but it will be empty.
5. Set a value for this property:
   - Ensure the cursor is on the right side of `::` (one half-space is required).
   - Create a link by typing `[[]]` and selecting a page name from the options that appear in the center.
6. This completes the setup for one page tag.

### Example:
```
tags:: [[Page A]]
```

### To Add Multiple Page Tags:
1. Add a comma `,` after `]]` and create another link as before.

### Example:
```
tags:: [[Page A]], [[Page B]]
```

### Useful Links:
1. [Properties (docs.logseq.com)](https://docs.logseq.com/#/page/properties)
2. [Page Links vs. Tags in Logseq](https://aryansawhney.com/pages/page-links-vs-tags-in-logseq/#special-case-page-tags)

---

## Hierarchy

The hierarchy feature in Logseq allows you to group pages at different levels by adding a slash `/` to page names. This helps in organizing information into various categories, projects, and more.

### Example:
```
Parent Page/Child Page
```

### How to Create Pages with Hierarchies

1. Separate page names with a slash `/` to create a hierarchy.

### Example:
```
Logseq/Plugin
```

### Notes:

1. You don’t need an existing parent page. If you start with a child page, the parent page will be created automatically (and will be empty).
2. You can use hierarchies when creating new pages using links.
   - If a page name at any hierarchy level contains a space, enclose it in `[[]]` to ensure correct page creation.
3. Avoid making hierarchies too deep, as it can become hard to manage if changes are needed later.
   - Consider that tags may change in the future. If you change the parent page name, all its subpages’ names will be updated as well.
4. Linked references to child pages are included in the parent page's "Linked References," which can be both an advantage and a disadvantage.
5. Hierarchy is also referred to as "namespaces."

### Useful Link:
1. [How to Use Namespaces](https://www.logseqmastery.com/blog/logseq-namespaces)

---
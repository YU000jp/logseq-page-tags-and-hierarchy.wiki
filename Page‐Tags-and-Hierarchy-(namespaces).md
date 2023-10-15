Page tags and hierarchies create collections of links within page content.
# Page-Tags

Logseq's Page Tags feature allows users to add keywords and categories related to each page. This enables users to tag pages, making it easier to organize related information. For example, tags like projects, categories, priorities, and importance can be added to pages. Later on, users can search for specific tags to quickly find related pages.


- [How to set] Add to first block as page properties on any page. Select the first block of the page. Enter "::" at the beginning. Then will show a suggest list. Select "tags" to specify page tags. If then enter `[[` as the value, a list of pages will be suggested. `[[ ]]` is not required, but will not be suggested.
- Like `tags:: [[AA]], [[BB]]`

Links
 1. [Properties (docs.logseq.com)](https://docs.logseq.com/#/page/properties)
 1. [Page-links vs Tags](https://aryansawhney.com/pages/page-links-vs-tags-in-logseq/#special-case-page-tags)

# Hierarchy (namespaces)

Logseq's Hierarchy is a function that helps users organize information hierarchically. It enables the grouping of pages with parent-child relationships, making it possible to manage information more systematically. Users can create parent pages and place related sub-pages beneath them. Using this hierarchical structure, information at different levels, such as projects, subprojects, tasks, and sub-tasks, can be organized. Hierarchy is particularly useful for conducting detailed research on various topics. If the page name contains spaces, surround it with `[[ ]]`.

- [How to use] Insert slashes in a page name to create what is called "hierarchy".
- like `[[Logseq/Plugin/Page-tags and Hierarchy]]`

Link
 1. [How to use namespaces](https://www.logseqmastery.com/blog/logseq-namespaces)

It turns out that Logseq has a macro to show the hierarchy. Example: `{{namespace PAGE}}`
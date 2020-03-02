# Welcome to the guidelines wiki!

We hope to provide you some information on how to edit theses guidelines.

The MEI Guidelines are basically maintained in Markdown-Syntax. Nevertheless some custom implementations help on linking to other sections or linking to resp. including element or attribute definitions or code-examples.

## Including XML-examples

XML code examples are maintained in separate XML files. In order to include a file's contents at a specific location use the following code:

```markdown
{% include mei example="FODLER/FILENAME.xml" valid="" %}
```

e.g.

```markdown
{% include mei example="shared/shared-sample017.xml" valid="" %}
```

The result can be seen at e.g.: https://music-encoding.org/guidelines/v4/content/shared.html

## Linking to other Sections

If you want to link to another section of the MEI Guidelines please locate the corresponding file and retrieve its  `sectionid` from the markdown header, e.g.:

```markdown
---
layout: sidebar
sidebar: s1
version: "v4"
title: "The MEI Header"
sectionid: "header"
---
```

Now in order to insert a link into your document use the following code template:

```markdown
{% include link id="SECTIONID" %}
```

For linking to the section where the `sectionid` is ‘header’ the result would be the following:

```markdown
{% include link id="header" %}
```

## Including images

```markdown
{% include figure img="modules/cmn/K543_m1-3_exc.png" caption="Shared stems" %}
```
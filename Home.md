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
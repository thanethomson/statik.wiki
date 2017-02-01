**Statik** aims to be a simple, yet powerful, generic static web site generator.
Instead of forcing you to adhere to a particular data structure/model (like the
standard blog data model, with posts, pages and tags),
**Statik** allows you to define your own data models in YAML format, and
instances of those data models either in YAML or Markdown. This is all loaded
into an in-memory [SQLAlchemy](http://www.sqlalchemy.org/) SQLite database
when rendering your *views*.

Then, code up your templates using the [Jinja2](http://jinja.pocoo.org/)
templating engine (very similar to the Django templating engine), or
[Mustache](http://mustache.github.io/) templates.

Finally, define your *views* (either complex or simple) in YAML format,
telling **Statik** how to render your data and templates to specific URLs for
your shiny new static web site. Write queries for your views in SQLAlchemy's
[ORM syntax](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.html),
or [MLAlchemy](https://github.com/thanethomson/MLAlchemy) to make your
life easier.

## Contents
* [Installation](Installation)
* [Simple project setup walk-through](Walkthrough)
* [Project configuration](Project-configuration)
* [Models](Models)
* [Data](Data)
* [Templating engine](Templating)
  * [Jinja2 templates](Jinja2-templates)
  * [Mustache templates](Mustache-templates)
* [Views](Views)
* [Querying data](Querying-data)
* [Custom template tags and filters](Custom-template-tags-and-filters)
* [Pagination](Pagination)
* [Themes](Themes)
* [Safe mode](Safe-mode)
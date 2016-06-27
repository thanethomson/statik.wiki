**Statik** uses [Jinja2](http://jinja.pocoo.org/) as its templating engine, so if you're familiar with [Django](https://www.djangoproject.com/)'s templating engine it'll be pretty easy to get into using **Statik**'s.

This guide will only cover the basics of **Jinja2** templating. For more details, the [Jinja2 Template Designer Documentation](http://jinja.pocoo.org/docs/dev/templates/) will help.

## Variables
One of the most powerful features of any templating engine is its ability to embed variable values when rendering the templates. **Statik** template variables can come from two different places:

1. **Project context** - In your `config.yml` file within your project, you can define a `context` variable with both `static` and `dynamic` context. See the [Project Configuration](Project%20Configuration) documentation for more details.
2. **Views** - Every view can also define `context` variables. See the [Views](Views) documentation on how to configure views.
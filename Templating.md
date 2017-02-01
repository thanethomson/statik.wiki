As of `v0.16.0` of **Statik**, you can choose to either construct your templates using [Jinja2](http://jinja.pocoo.org/) or [Mustache](http://mustache.github.io/), or a combination of the two (depending on whether or not you're running in [safe mode](Safe-mode)).

## Engine Specifics
For specific information on using either supported template engine, please see the following pages.

* [Jinja2 templates](Jinja2-templates)
* [Mustache templates](Mustache-templates)

## Configuration
Since it's possible to mix your templates, and there's the possibility of overlap between the two kinds of templates, **Statik** needs to know the precedence to give to each engine. To indicate this to **Statik**, make sure to include the `templates` configuration in your `config.yml` file. This is the default:

```yaml
templates:
  providers:
    - jinja2
    - mustache
```

As such, if one of your views specifies a template called `home`, and you have a `home.html.jinja2` and a `home.html.mustache` in your `templates` folder, it will give preference to `home.html.jinja2`.

If you want to force the template engine to only use a specific provider, you can simply do the following:

```yaml
templates:
  providers:
    - mustache
```

This will force the engine to only support Mustache templates. This will allow you to simply call your template files, for example, "home.html" and the engine will assume they are Mustache templates. Similarly, for Jinja2-only support, only specify the `jinja2` provider.
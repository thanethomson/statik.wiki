Defining your data models with **Statik** is a breeze. It's important to note that every YAML file in your project's `models/` folder represents a database table in the in-memory SQLite database. Therefore, if you create a file called `models/MyModel.yml`, **Statik** will create a corresponding `MyModel` table (the filename minus the extension) with the relevant fields within it.

## Model Format
Your model file should adhere to the following format:

```yaml
field1-name: Field1Type
field2-name: Field2Type
field3-name: Field3Type
# etc.
```

Field names with hyphens in the names will automatically have their hyphens converted into underscores (_), so `field1-name` will be converted into `field1_name`, and so on.

## Standard Fields
The following standard field types are currently supported:

* `String` - A simple string field (a standard `VARCHAR` field in SQLite)
* `Integer` - A 32-bit signed integer (`INT` field in SQLite)
* `DateTime` - A standard `DATETIME` type in SQLite
* `Text` - A larger text field than the `String` field (`TEXT` field in SQLite)
* `Boolean` - Simple boolean true/false value field
* `Content` - A `Text` field whose contents are automatically interpreted as Markdown content from the main content of a Markdown file.

## One-to-Many and Many-to-One Relationships
Standard SQL foreign key relationships are supported in the following way: if you have two models defined, say `ModelA` and `ModelB`, where `ModelA` is defined as:

```yaml
field1: String
field2: Integer
```

and `ModelB` is defined as:

```yaml
field1: Integer
model-a: ModelA
```

you will see that `ModelB` has a `FOREIGN KEY` relationship to `ModelA` on the field `model-a`. This allows you to query the related model in your views' queries:

```yaml
# yourview.yml
# ...
context:
  dynamic:
    model-b: session.query(ModelB).filter(ModelB.field1 == 1).first()
```

```html+jinja
<!-- yourtemplate.html -->
{{ model_b.model_a.field2 }}
```
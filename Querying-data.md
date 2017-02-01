Since **Statik** allows for you to specify your own data model and data, you'll naturally need a way to query that data. Queries are parsed and executed after parsing your [views](Views), but just before [templates](Templating-engine) are processed to produce the final static web site.

Queries can be supplied in two places:

* Your project's [configuration file](Project-configuration) (`config.yml`). These queries are executed only once and are made available throughout all of your templates.
* Your [views](Views). These queries are executed once for each relevant view, and the results of these queries are only available within the relevant view's template.

Queries can also be supplied using two different kinds of syntax:

* Raw Python and SQLAlchemy queries.
* [MLAlchemy](https://github.com/thanethomson/MLAlchemy) queries.

(TBC)
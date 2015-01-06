![](https://www.lucidchart.com/publicSegments/view/54abbd19-edb4-4717-8e13-0ad00a00c37c/image.png)

This is loosely based on how SuveryMonkey models their periodic surveys. 


`Survey`s are named and included a nominal ability to have a hierarchy of `Survey`s (to address [#17](../issues/17)) although I would actually implement with [django-mptt](http://django-mptt.readthedocs.org/en/latest/tutorial.html)

A `Survey` has many `Collector`s which are open for a period determined by `Survey.period` (days).  Both the open and closed date are stored on the `Collector` so that the survey can change periods without affecting previous collections. (Addresses [#20](../issues/20) and [#21](../issues/21))

Each `Response` is linked backed to the open `Collector` at the time of creation. Stats aggregation can then be by `Collector.id` rather than trying to aggregate by dates.
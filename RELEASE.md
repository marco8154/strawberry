---
release type: patch
---

This release fixes `JSON` defaults being shared between requests.

When a client omitted an argument or input field whose default is a `JSON`
value, or a list of them, every request got the same dicts and lists. A
resolver that changed them changed the default for all the following requests:

```python
import strawberry
from strawberry.scalars import JSON


@strawberry.input
class Filter:
    options: JSON = strawberry.field(default_factory=lambda: {"tags": {}})


@strawberry.type
class Query:
    @strawberry.field
    def search(self, filter: Filter) -> JSON:
        filter.options["tags"]["seen"] = True
        filter.options["count"] = filter.options.get("count", 0) + 1

        return filter.options
```

Each `{ search(filter: {}) }` request now returns `{"tags": {"seen": true}, "count": 1}`,
instead of a count that grows with every request. Strawberry now copies the
plain dicts and lists in scalar values when it converts the arguments, like it
already did for lists of scalars. Subclasses of `dict` and `list` and other
objects are passed as they are.

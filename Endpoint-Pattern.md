```javascript
// Endpoints with path-like syntax and glob-like patterns
"user/*"
"article/**"

// Endpoints with REST syntax
"user/:name"
"article/:id/comments"

// Non structured endpoints
"This endpoint (.+?) just a regular expression"
"[a-z] options of events can be matched from this endpoint"

// Array based endpoints
["name", Anything]
```

The **Endpoint** is and object that encapsulates a pattern describing events to be selected. The concept is borrowed from [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) API endpoints, but generalized to cover any pattern that matches a set of simple String or Array structures that are used to describe events.

Endpoints work better when using [Structure Event Naming](Structured-Event-Naming-Pattern). Endpoints that describe event objects with many properties are said to be [Multidimensional](Multidimensional-Event-Endpoints-Pattern), which is the further generalization of the REST endpoint concept.

Regular method definitions in object oriented languages can be thought of as attaching a callback to a simple endpoint that consist of a string with strict syntax rules and only limited variability range in the possible arguments. A method call can be thought of as an event emission. The regular EventEmitter interface represents a generalization of the concept in the sense that it adds the possibility of attaching multiple callbacks to the same emission: the Endpoint Pattern introduces a further generalization by removing the restriction of fix string event names.
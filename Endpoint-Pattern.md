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

The **Endpoint** is an object that encapsulates a pattern describing events to be selected. The concept is borrowed from [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) API endpoints, but generalized to cover any pattern that matches a set of simple String or Array structures that are used to describe events.

Endpoints work better when using [Structure Event Naming](Structured-Event-Naming-Pattern). Endpoints that describe event objects with many properties are said to be [Multidimensional](Multidimensional-Events-Pattern), which is the further generalization of the REST endpoint concept and considers not just a single "master property" of the Event (the HTTP path in REST) but an arbitrary set of properties (in REST this could be other HTTP headers).

Regular method definitions in object oriented languages can be thought of as attaching a callback to a simple endpoint that consist of a `string` composed of a small set of possible character and a range of possible arguments (akin to specifying something as "methodName/:argument1/:argument2" in REST). A method call can be thought of as an event emission. Node's [EventEmitter interface](http://nodejs.org/api/events.html) represents a generalization of the concept in the sense that it adds the possibility of attaching multiple callbacks to the same emission. The Endpoint Pattern is yet a further generalization, mainly by removing the restriction of only matching fix `string` event names.

Object Pattern
--------------

This pattern can also be described as the **Object Pattern** pattern, although the name is a little repetitive. The idea is that and Endpoint object can sometimes be the result of the compilation of an [Object Pattern Notation string](Object-Pattern-Notation). The **Object Pattern Notation** is a notation for describing JSON-style object structures in very much the same way that standard regular expressions are used to describe strings.
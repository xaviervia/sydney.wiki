```javascript
// Simple character delimited hierarchical event naming
"structured:event:name"   // Event               
"structured:*:name"       // Endpoint that will match it

"structured:*:*"          // Other endpoints that will also match
"**"
"structured:**"
"**:name"

// Array-based hierarchical event naming
["structured", "event", "name"]  // Event
["structured", "*", "name"]      // Endpoint
```

**Structured Event Naming** refers to using event descriptions that reflect a hierarchy of events in the system. The premise is that the design of event oriented APIs should closely follow [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) conventions: a hierarchical, path-like formation rule where the leftmost (or rightmost, depending on the convention) item is the most general one and further additions represent more specific resources. 

The inspiration for the **Structured Event Naming pattern** comes from web frameworks such as [Sinatra](http://www.sinatrarb.com/) that treat the path of the HTTP Request as an event which is matched against a series of _routes_, also called _endpoints_. [Endpoint](Endpoint-Pattern) is the generalized name used in this context for descriptions of events with structured names. 

The pattern established that event names should follow a hierarchical naming structure and that the strings used in each part of the hierarchy should reflect resources in the application domain. In that sense, the Structured Event Naming is really just a generalization of REST for event oriented architectures. The syntax of the event name is not defined by the pattern, and can be an Array or a structured String or any other data structure that can be interpreted in a hierarchical manner. The pattern specifies though a single dimensional hierarchy, meaning that using complex objects to describe an event is the further generalization of this concept and lies in the scope of the [Multidimensional Event Endpoints Pattern](Multidimensional-Event-Endpoints-Pattern).
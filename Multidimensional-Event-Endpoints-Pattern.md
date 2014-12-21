```javascript
// Multidimensional event
var event = {
  "dimension1": ["some", "structured", "content"],
  "dimension2": "flat content"
}

// Multidimensional endpoint with wildcards (will match the event above)
var endpoint = {
  "dimension1": ["**"],
  "dimension2": "*"
}
```

**Multidimensional Event Endpoints** builds on top of [Structured Event Naming](Structured-Event-Naming-Pattern). Event objects in the **Multidimensional Event Endpoints** pattern have at least two properties instead of being simple `String`s or `Array`s. Each property is regarded as a _dimension_ of the Event, and each property can be separately matched against an pattern describing it as part of a multidimensional endpoint.

The reason for calling this type of events _multidimensional_ is that you can visualize them as regular events extending in different dimensions, each independent of the other. The event objects can be seen as [vectors](http://en.wikipedia.org/wiki/Vector_%28mathematics_and_physics%29) describing arrangements of properties that can be dealt with separately. The focus of the pattern is in the fact that the properties are in fact separated dimensions and should work as much as possible independently from one another.
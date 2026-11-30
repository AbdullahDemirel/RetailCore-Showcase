# Spring Boot REST Controller

*TR.* Temsili ve sadeleştirilmiş kesit. Bir veri oluşturma isteğinde HTTP sorumluluklarını gösterir. İstek doğrulaması, sonuç DTO’su ve HTTP 201 yanıtı denetleyicide kalır. İş kararı bir arayüze devredilir.

*EN.* A simplified, illustrative excerpt. It shows request validation, a response DTO and an HTTP 201 response. An injected interface handles the underlying operation.

```java
// Excerpt from an illustrative controller for shelf labels.
// Imports, enclosing class and service implementation are omitted.

@PostMapping("/examples/shelf-labels")
ResponseEntity<LabelView> createLabel(
        @Valid @RequestBody LabelRequest request) {

    LabelView label = labelCommands.create(request);

    URI location = UriComponentsBuilder
            .fromPath("/examples/shelf-labels/{id}")
            .buildAndExpand(label.id())
            .toUri();

    return ResponseEntity.created(location).body(label);
}
```

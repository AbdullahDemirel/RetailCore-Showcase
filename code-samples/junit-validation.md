# JUnit unit test

*TR.* Temsili JUnit kesiti. Geçerli veri ile iki sınır ihlalini test eder. Hata mesajının diline bağlanmak yerine doğrulamanın işaretlediği alanları kontrol eder.

*EN.* An illustrative JUnit excerpt. It checks valid input and two invalid boundary values. Assertions inspect the rejected fields independently of localized error text.

```java
// Excerpt from a JUnit test with a Jakarta Validator fixture.
@Test
void acceptsValidLabel() {
    var request = new LabelRequest("Seasonal offer", "SHELF-08", 1);
    assertThat(validator.validate(request)).isEmpty();
}

@ParameterizedTest
@ValueSource(ints = {0, 26})
void rejectsCopiesOutsideAllowedRange(int copies) {
    var request = new LabelRequest("Seasonal offer", "SHELF-08", copies);

    var fields = validator.validate(request).stream()
            .map(violation -> violation.getPropertyPath().toString())
            .toList();

    assertThat(fields).containsExactly("copies");
}
```

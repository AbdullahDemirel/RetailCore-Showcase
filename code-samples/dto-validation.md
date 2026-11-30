# Java DTO and validation

*TR.* Temsili DTO alanları. Zorunlu alanları, okunabilir metin sınırını ve biçim kuralını API sınırında tanımlar. Bağlam gerektiren kontroller servis katmanına aittir.

*EN.* A sample DTO field list. Required values, length limits and format constraints are declared at the API boundary. Context-dependent rules belong in the service.

```java
// Field list excerpt from an illustrative LabelRequest record.
// The record declaration and unrelated fields are omitted.

        @NotBlank
        @Size(max = 60)
        String title,

        @NotBlank
        @Pattern(regexp = "[A-Z0-9-]{3,20}")
        String labelCode,

        @NotNull
        @Min(1)
        @Max(25)
        Integer copies
```

# React and TypeScript UI

*TR.* Temsili bileşen kesiti. TypeScript ile sınırlı durumları tanımlar ve yükleniyor, boş ve dolu sonuçlar için ayrı görünümler sunar. Fonksiyonun dış sözleşmesi ve veri erişimi örneğin dışındadır.

*EN.* An illustrative component excerpt. TypeScript describes the allowed states and React renders the loading, empty and populated views. The component declaration and data fetching are omitted.

```tsx
type LabelListState =
  | { kind: 'loading' }
  | { kind: 'ready'; labels: readonly LabelView[] }

// Excerpt from the component body.
if (state.kind === 'loading') {
  return <p role="status">Loading labels…</p>
}

if (state.labels.length === 0) {
  return <p>No shelf labels yet.</p>
}

return (
  <ul aria-label="Shelf labels">
    {state.labels.map(label => <li key={label.id}>{label.title}</li>)}
  </ul>
)
```

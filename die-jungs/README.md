# Die Jungs – Landingpage

Eine Datei (`index.html`) mit zwei Ansichten:

- **Start**: Hund, Bildergalerie, PayPal-Spenden, Spender-Top-Liste
- **BANG!** (`index.html#bang`): Siege-Bestenliste

Nach dem Merge in `main` veröffentlicht der vorhandene GitHub-Pages-Workflow die Seite unter
`https://matzeax.github.io/W-rfel/die-jungs/`.

## Vor dem Livegang

1. **PayPal**: In `index.html` ganz unten im Block `HIER PFLEGEN` bei `PAYPAL_ME` deinen
   PayPal.me-Namen eintragen (z. B. `'MaxMuster'` für `paypal.me/MaxMuster`).
   Solange das Feld leer ist, zeigt der Button nur den Hinweis „wird gerade eingerichtet“.
2. **Fotos**: Drei Bilder in den Ordner `bilder/` legen:
   - `bilder/foto1.jpg` – Die Jungs
   - `bilder/foto2.jpg` – unser Hund
   - `bilder/foto3.jpg` – Spieleabend

   Fehlt ein Foto, erscheint automatisch ein Platzhalter. Querformat (4:3) passt am besten.

## Listen pflegen

Im Block `HIER PFLEGEN`:

```js
const SPENDEN = [
  { name: 'Matthias Ax', betrag: 2000, beispiel: true }, // Muster
  { name: 'Vorname Nachname', betrag: 50 },              // echte Spende
];

const SIEGE = [
  { name: 'Matthias', siege: 7 },
];
```

- Einträge mit `beispiel: true` werden sichtbar als „Beispiel“ markiert. Sobald es mindestens
  eine echte Spende gibt, blendet die Seite die Beispiel-Einträge automatisch aus.
- Sortiert wird automatisch, Platz 1–3 stehen auf dem Treppchen.
- PayPal meldet Spenden nicht an die Seite: Neue Spenden trägst du nach Eingang selbst ein
  (Name steht in der PayPal-Nachricht des Spenders).

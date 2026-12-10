# Krav — Identitet-prenumeration Test API

## FKPOC-1608 — `individ: Idtyp` i TriggerRequest (0.1.0)

### Bakgrund

Identitet (typ + värde) beskrivs med komponenten `Idtyp { typId, varde }` i Rimfrosts kontrakt. `TriggerRequest` (bodyn i `POST /test/identitet-data-changed`) hade i stället de platta fälten `idtyp`/`idvarde`. Normen och övriga avvikare beskrivs i berättelsen FKPOC-1596.

### Krav

- **IDN-FR-01.1** En identitet (typ + värde) i ett request- eller response-body ska beskrivas med komponenten `Idtyp`, som har de obligatoriska strängfälten `typId` och `varde`.
- **IDN-FR-01.2** Ett schema som innehåller en identitet ska referera till `Idtyp` (`$ref`) under ett beskrivande fältnamn, i stället för att ha platta identitetsfält.
- **IDN-FR-01.3** Beskrivningstexter (description, felmeddelanden) ska använda namnen `typId`/`varde`.
- **IDN-FR-01.4** Ett kontrakt där `$ref` till `Idtyp` står med syskon-keywords (t.ex. `description`) ska vara OpenAPI 3.1.0, så att `$ref` kan skrivas direkt utan `allOf`-wrapper.
- **IDN-FR-05.1** `TriggerRequest` ska ha det obligatoriska fältet `individ` av typen `Idtyp` i stället för `idtyp`/`idvarde`.
- **IDN-FR-05.2** Kontraktet släpps som en ny brytande version (0.1.0) med en CHANGELOG-post som beskriver den brytande ändringen.

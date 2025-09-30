# Klaras Ordkoll

Snäll stavningsträning för engelska ↔ svenska som körs direkt i webbläsaren. Byggt för Chromebook.

## Spela
Öppna: `https://DITT-NAMN.github.io/klaras-ordkoll/`  
Klicka på kugghjulet ⚙️ för inställningar (import av ord).

## Så funkar det
- Välj riktning: Engelska → Svenska eller Svenska → Engelska.
- Skriv svaret och tryck **Kontrollera**.
- Rätt svar visas och nästa ord laddas automatiskt efter en kort paus.
- **Visa svar** visar facit men byter inte ord.
- **Hoppa över** tar direkt nästa ord.
- Streak-belöningar vid 5, 10 och 20 i rad.
- Mjuka, vänliga ljud (chime vid rätt, mjuk “woop” vid fel).

## Lägg till nya ord (behåller gamla)
1. Klicka på ⚙️.
2. Välj en JSON-fil med veckans ord. Tidigare ord ligger kvar och dubbletter tas bort.
3. Efter import visas hur många ord som lades till.

### JSON-format
Du kan använda antingen en enkel lista…

```json
[
  { "front": "balcony", "back": "balkong" },
  { "front": "here", "back": "här" }
]

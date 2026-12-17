# To-do: renteverandering in rekencode (passief-inkomen-app)

## Probleem
Als je de rente aanpast (bijv. naar 2,75% per 23 dec), kloppen de oudere bedragen daarna niet meer. Vermoedelijk wordt de nieuwe rente met terugwerkende kracht over de hele historie toegepast.

## Te onderzoeken
- Hoe wordt de rente nu opgeslagen: één waarde of met ingangsdatum?
- Herberekent de app de opgebouwde rente bij elke opening vanaf de startdatum?
- Worden al uitgekeerde/bijgeschreven bedragen opgeslagen of steeds opnieuw berekend?

## Gewenste werking
- Rente als historie: lijst van `{rente, ingangsdatum}`.
- Berekening per periode: elke periode met de rente die toen gold.
- Bedragen vóór de ingangsdatum blijven ongewijzigd.
- Bij invoer van een nieuwe rente: ingangsdatum verplicht (standaard vandaag).
- Migratie: bestaande rente omzetten naar eerste historie-item met de oorspronkelijke startdatum.

## Testgeval
Rente 3% vanaf start → 2,75% per 23 dec. Saldo t/m 22 dec moet gelijk blijven aan vóór de wijziging.

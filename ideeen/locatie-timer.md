# Idee: locatiegebonden timer

## Kern
Timer start en stopt automatisch op basis van locatie. Aankomst op werk = timer start, vertrek = timer stopt. Geen handmatige invoer.

## Werking
- Gebruiker legt locaties vast (werk, sportschool, klant X…) met straal (bijv. 100–300 m).
- Geofence **enter** → sessie start; **exit** → sessie stopt.
- Meerdere locaties tegelijk, elk met eigen teller.
- Optionele vertraging (bijv. 5 min) om GPS-ruis en kort weglopen (lunch, parkeerplaats) te negeren.

## Functies
- Overzicht per dag/week/maand per locatie.
- Handmatig corrigeren of toevoegen van sessies.
- Pauze-detectie (kort weg = pauze, niet nieuwe sessie).
- Overuren t.o.v. contracturen (bijv. 40 u/week).
- Export CSV/PDF (urenregistratie, werkgever, belasting/reiskosten).
- Notificatie bij start/stop ("Timer gestart: Werk 08:12").
- Optioneel: wifi-netwerk of Bluetooth-beacon als extra trigger (nauwkeuriger binnen).

## Doelgroepen
- Werknemers met overuren / flexuren.
- ZZP'ers met meerdere klantlocaties (facturatie).
- Persoonlijk: tijd in sportschool, kantoor vs. thuiswerken.

## Techniek (Android)
- Geofencing API (Google Play Services) — batterijzuinig, geen continue GPS.
- Permissies: `ACCESS_FINE_LOCATION` + `ACCESS_BACKGROUND_LOCATION` (strenge Play Store-review: duidelijke rechtvaardiging + privacyverklaring vereist).
- WorkManager/foreground service voor betrouwbaarheid; let op batterij-optimalisatie per fabrikant (Samsung, Xiaomi).
- Lokale opslag (Room), geen locatiedata naar server → privacy-argument.

## Verdienmodel
- Gratis met AdMob (zelfde aanpak als bestaande app).
- Pro (eenmalig/abonnement): onbeperkt locaties, export, geen advertenties.

## Risico's / aandachtspunten
- Geofence-trigger soms vertraagd (minuten) → correctiemogelijkheid essentieel.
- Background-location-beleid Google Play.
- Concurrentie bestaat (bijv. geofence-urenregistratie-apps) → onderscheid via eenvoud, NL-taal, privacy.

## Open vragen
- Losse app of module in bestaande passief-inkomen-app?
- Alleen tijd, of ook reiskilometers (woon-werk) meenemen?

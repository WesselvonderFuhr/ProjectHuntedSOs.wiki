Jump to: [Applicatie](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#applicatie) - [Website](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#website)

# Android applicatie
Jump to:
[General](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#general) - [Agenten](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#agenten) - [Boeven](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#boeven)
## General

## Spelers
### Melding ontvangen bij verlaten van speelgebied
**Opdracht**: Loop uit het speelgebied en keer terug.<br />
**Scenario**: De speler loopt een richting op en na verloop van tijd bevindt deze zich buiten het speelgebied. De telefoon zal gaan trillen en een melding geven. Keer terug naar het speelgebied en de telefoon stopt met trillen en geeft geen melding weer.<br />
**Voorbereiding**: Speler zit in een spel en bevindt zich in het speelgebied.<br />

### Meespelen met een spel
**Opdracht**: Log via de android app in met de naam en de ontvangen code.<br />
**Scenario**: De speler wil meedoen met het spel na het ontvangen van een code. Deze voert de speler in en zal dan als politie/boef mee kunnen spelen.<br />
**Voorbereiding**: Beheerder heeft een code gestuurd.<br />

### Help info zien
**Opdracht**: Ga naar het hulpscherm<br />
**Scenario**: Als speler is er iets onduidelijks waar die info over wil inzien.<br />
**Voorbereiding**: De speler is ingelogd.<br />

## Agenten
### Boeven vinden
**Opdracht**: Vind een boef.<br />
**Scenario**: Je bent een agent en je wilt een boef vinden om te vangen. Vind de boef.<br />
**Voorbereiding**: Voeg een boef toe met een locatie die buiten de vangafstand van de agent zit.<br />

### In beslag genomen buit inzien
**Opdracht**: Bekijk je in beslag genomen buit.<br />
**Scenario**: Je bent een agent en je hebt van een boef buit in beslag genomen. Navigeer via het menu naar "Beschermde buit".<br />
**Voorbereiding**: Je bent ingelogd als agent en hebt buit in beslag genomen.<br />

### Boeven vangen
**Opdracht**: Vang een boef.<br />
**Scenario**: Je bent een agent en je staat naast een boef. Vang de boef met de app.<br />
**Voorbereiding**: Voeg een boef toe met een locatie die binnen de vangafstand van de agent zit.<br />

### Kaart inzien
**Opdracht**: Vind het speelveld, de gevangenis en de eigen locatie op de kaart.<br />
**Scenario**: Je bent net ingelogd als agent en hebt de kaart open.<br />
**Voorbereiding**: Voeg een speelveld en een gevangenis toe aan de toebehorende game van de speler.<br />

## Boeven
### Gearresteerd zijn
**Opdracht**: Controleer of acties uit te voeren zijn terwijl je gearresteerd bent.<br />
**Scenario**: Als boef ben je gearresteerd, dit is nu zichtbaar op je scherm. Ook is het niet meer mogelijk om te navigeren naar de pagina “buit stelen”.<br />
**Voorbereiding**: Zet “Arrested” property op true van de geteste user.<br />

### Buit stelen
**Opdracht**: Steel een bestaande schat.<br />
**Scenario**: Je hebt een QR-code van een schat gevonden, en als boef wil je deze stelen om zo het spel uiteindelijk te kunnen winnen.<br />
**Voorbereiding**: Zet het _id van een bestaande Loot om in een QR-code.<br />
**Opdracht**: Steel een onbestaande schat.<br />
**Scenario**: Je hebt een QR-code gevonden waarvan je denkt dat het een schat is, en als boef wil je schatten stelen. Je probeert deze te stelen.<br />
**Voorbereiding**: Zet een onbestaand _id van Loot om in een QR-code.<br />

### Gestolen buit inzien
**Opdracht**: Bekijk je gestolen buit.<br />
**Scenario**: Je bent een boef en hebt buit gestolen. Navigeer via het menu naar "Gestolen buit".<br />
**Voorbereiding**: Je bent ingelogd als boef en hebt buit gestolen.<br />

### Kaart inzien
**Opdracht**: Vind het speelveld, de gevangenis en de eigen locatie op de kaart.<br />
**Scenario**: Je bent net ingelogd als boef en hebt de kaart open.<br />
**Voorbereiding**: Voeg een speelveld en een gevangenis toe aan de toebehorende game van de speler.<br />

# Website
## Beheerder
### Inloggen
**Opdracht**: Log in op de website<br />
**Scenario**: Je wilt als beheerder kunnen inloggen op de website zodat je het spel kan configureren.<br />
**Voorbereiding**: De beheerder heeft inloggegevens<br />

### Uitleg
**Opdracht**: Klink in het menu links op "uitleg".<br />
**Scenario**: Er is iets onduidelijk voor de beheerder wat in de uitleg terug te vinden is.<br />
**Voorbereiding**: De beheerder is ingelogd.<br />

### Toegangscodes genereren
**Opdracht**: Genereer toegangscodes voor politie en boeven.<br />
**Scenario**: De beheerder wil een spel configureren en spelers codes sturen. Deze worden via de website gegenereerd.<br />
**Voorbereiding**: Ridderbier heeft een account aangemaakt met een spelcode voor de beheerder om te gebruiken.<br />

### Buit toevoegen
**Opdracht**: Voeg buit toe, en bevestig dat deze is toegevoegd.<br />
**Scenario**: Je bent als beheerder het spel aan het opzetten, en bent de verschillende buit aan het toevoegen aan het spel.<br />
**Voorbereiding**: <br />

**Opdracht**: Voeg buit toe met al bestaande naam, en bevestig dat deze is toegevoegd onder een andere QR code.<br />
**Scenario**: Je bent als beheerder het spel aan het opzetten, en bent de verschillende buit aan het toevoegen aan het spel.<br />
**Voorbereiding**: <br />

### Gevangenis instellen
**Opdracht**: Stel de gevangenis in, en bevestig dat deze aangepast is.<br />
**Scenario**: Je bent als beheerder het spel aan het opzetten, en bent de gevangenis aan het instellen.<br />
**Voorbereiding**: Kijk naar de initiële waarde van de gevangenis voordat je hem aanpast.<br />

### Spelers buiten speelgebied
**Opdracht**: Bekijk welke spelers buiten het speelgebied zijn.<br />
**Scenario**: Je bent als beheerder het spel aan het begeleiden, je wilt kijken welke spelers op dit moment buiten het speelgebied zijn.<br />
**Voorbereiding**: De beheerder heeft een spel aangemaakt en de spelers doen mee.<br />

### Speelgebied instellen
**Opdracht**: Stel het speelgebied in, en bevestig dat deze aangepast is.<br />
**Scenario**: Je bent als beheerder het spel aan het opzetten, en je bent het speelgebied aan het instellen. Je wilt niet dat de spelers huizen zien als speelgebied.<br />
**Voorbereiding**: De beheerder is ingelogd.<br />

### Speelgebied inzien
**Opdracht**: Bekijk het gemaakte speelgebied<br />
**Scenario**: Je wilt als beheerder inzien hoe het speelgebied er uit ziet.<br />
**Voorbereiding**: De beheerder is ingelogd en het speelgebied is ingesteld.<br />

### Eindtijd instellen
**Opdracht**: Stel de eindtijd van het spel in<br />
**Scenario**: Je wilt als beheerder de eindtijd instellen zodat je het spel kan starten.<br />
**Voorbereiding**: De beheerder is ingelogd.<br />

### Spel starten
**Opdracht**: Start het spel<br />
**Scenario**: Je wilt als beheerder het spel starten zodat er gespeeld kan worden.<br />
**Voorbereiding**: De beheerder is ingelogd en de eindtijd is ingesteld.<br />

### Spel beëindigen
**Opdracht**: Beëindigen het spel<br />
**Scenario**: Je wilt als beheerder het spel beëindigen.<br />
**Voorbereiding**: De beheerder is ingelogd en het spel is begonnen.<br />

### Spel herstarten
**Opdracht**: Herstarten het spel<br />
**Scenario**: Je wilt als beheerder het spel herstarten zodat er opnieuw gespeeld kan worden.<br />
**Voorbereiding**: De beheerder is ingelogd en het spel is beëindigd.<br />
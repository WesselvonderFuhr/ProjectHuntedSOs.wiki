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

### Speelgebied
**Opdracht**: Blijf binnen het speelgebied.<br />
**Scenario**: De speler is ingelogd als boef of politieagent en er is door de spelleider een speelgebied ingesteld.<br />
Wanneer de speler buiten het speelgebied loopt, zal een waarschuwing op de telefoon afgaan en zal de speler terugkeren.<br />
**Voorbereiding**: De beheerder is ingelogd.<br />

## Agenten
### Boeven vinden
**Opdracht**: Vind een boef.<br />
**Scenario**: Je bent een agent en je wilt een boef vinden om te vangen. Vind de boef.<br />
**Voorbereiding**: Voeg een boef toe met een locatie die buiten de vangafstand van de agent zit.<br />

### Boeven vangen
**Opdracht**: Vang een boef.<br />
**Scenario**: Je bent een agent en je staat naast een boef. Vang de boef met de app.<br />
**Voorbereiding**: Voeg een boef toe met een locatie die binnen de vangafstand van de agent zit.<br />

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

# Website
## Beheerder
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
**Scenario**: Je bent als beheerder het spel aan het opzetten, en je bent het speelgebied aan het instellen.<br />
**Voorbereiding**: De beheerder is ingelogd.<br />


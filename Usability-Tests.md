Jump to: [Applicatie](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#applicatie) - [Website](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#website)

# Applicatie
Jump to:
[General](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#general) - [Agenten](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#agenten) - [Boeven](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/Usability-Tests#boeven)
## General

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
**Opdracht**: Controleer of acties uit te voeren zijn terwijl je gearresteerd bent<br />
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
**Voorbereiding**: <br />

### Speelgebied instellen
**Opdracht**: Stel het speelgebied in, en bevestig dat deze aangepast is.<br />
**Scenario**: Je bent als beheerder het spel aan het opzetten, en je bent het speelgebied aan het instellen.<br />
**Voorbereiding**: <br />

**Opdracht**: Blijf binnen het speelgebied.<br />
**Scenario**: De speler is ingelogd als boef of politieagent en er is door de spelleider een speelgebied ingesteld.<br />
Wanneer de speler buiten het speelgebied loopt, zal een waarschuwing op de telefoon afgaan en zal de speler terugkeren.<br />
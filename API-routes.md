Jump to: [Administrator](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/API-routes#Administrator) - [Speler](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/API-routes#Speler)

# Administrator
### Authenticatie
**URL**: /game/authenticate

**Method**: POST

**Params**: Name, Code

**Description**: Door met een unieke naam en code in te loggen krijgt de administrator een JWT die als bearer authentication gebruikt zal worden.

### Playfield
**URL**: /game/playfield

**Method**: PUT

**Body**: TODO

**Description**: Spelveld opsturen waar de spelers binnen moeten blijven.

### Jail
**URL**: /jail

**Method**: PUT

**Body**: ```{"location":
	{
		"latitude": X,
		"longitude": Y
	}}```

**Description**: Gevangenis opsturen waar de spelers starten en terugkeren.

### Loot (Create)
**URL**: /loot

**Method**: POST

**Body**: ```{"name": "name"}```

**Description**: Buit genereren voor de dieven.

### Loot (Read)
**URL**: /loot

**Method**: GET

**Description**: Buit inzien.

### Loot (Delete)
**URL**: /loot/:id

**Method**: DELETE

**Description**: Buit verwijderen.

### Accesscode (Create)
**URL**: /accesscode

**Method**: POST

**Body**: ```{"amount": X, "role": "role"}```

**Description**: Toegangscode genereren voor de spelers. Role is "Boef" of "Agent".

### Accesscode (Read)
**URL**: /accesscode

**Method**: GET

**Description**: Toegangscodes inzien.

### Accesscode (Delete)
**URL**: /accesscode:id

**Method**: DELETE

**Description**: Toegangscode verwijderen.

# Speler
### Authenticatie
**URL**: /accesscode/authenticate

**Method**: POST

**Params**: Name, Code

**Description**: Door met een unieke naam en code in te loggen krijgt de speler een JWT die als bearer authentication gebruikt zal worden.

### Jail
**URL**: /jail

**Method**: GET

**Description**: Gevangenis waar de speler start en terugkeert.
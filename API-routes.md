# General
Om de API te kunnen gebruiken moet men eerst authenticeren als Administrator of Speler. Hierbij krijgt men een JSON Web Token terug, die gedurende het spel altijd gebruikt zal worden om de gebruiker te authorizeren.

Stuur dus bij elk request, met uitzondering van /authenticate calls, deze JWT mee als Bearer authenticatie token.

Jump to: [Administrator](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/API-routes#Administrator) - [Speler](https://github.com/WesselvonderFuhr/ProjectHuntedSOs/wiki/API-routes#Speler)

### Game (Read)
**URL**: /game

**Method**: GET

**Description**: Alle games inzien.

### Game (Create)
**URL**: /game?password=wachtwoord

**Method**: POST

**Body**: ```{
    "name": "Karel"
}```

### Change Password
**URL**: /owner/changePassword

**Method**: PUT

**Body**: ```{ 
    new_password: "wachtwoord",
    verify_new_password: "wachtwoord"
}```

**Description**: Game toevoegen.

## Administrator
### Authenticatie
**URL**: /game/authenticate

**Method**: POST

**Params**: Name, Code

**Description**: Door met een unieke naam en code in te loggen krijgt de administrator een JWT die als bearer authentication gebruikt zal worden.

### Game
**URL**: /game

**Method**: GET

**Description**: Game inzien.

### Playfield (Update)
**URL**: /game/playfield

**Method**: PUT

**Body**: ```{"playfield": [[[{ "latitude": 0, "longitude": 0}]]]}```

**Description**: Spelveld(en) opsturen waar de spelers binnen moeten blijven. Index 0 van de tweede array laag is de polygon, de andere zijn cutouts.

### Playfield (Read)
**URL**: /game/playfield

**Method**: GET

**Description**: Spelveld(en) inzien waar de spelers binnen moeten blijven. Index 0 van de tweede array laag is de polygon, de andere zijn cutouts.

### OutOfBounds
**URL**: /player/outofbounds

**Method**: GET

**Returns**: [Spelers out of bounds]

**Description**: Inzien welke spelers er buiten het speelgebied zijn.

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
**URL**: /accesscode/:id

**Method**: DELETE

**Description**: Toegangscode verwijderen.

### Players
**URL**: /player

**Method**: GET

**Description**: Spelers inzien.

### Player
**URL**: /player/:id

**Method**: GET

**Description**: Speler inzien.

## Speler
### Authenticatie
**URL**: /accesscode/authenticate

**Method**: POST

**Params**: Name, Code

**Description**: Door met een unieke naam en code in te loggen krijgt de speler een JWT die als bearer authentication gebruikt zal worden.

### Player
**URL**: /player

**Method**: GET

**Description**: Speler inzien.

### Location
**URL**: /player/location

**Method**: PUT

**Body**: ```{"location":
	{
		"latitude": X,
		"longitude": Y
	}}```

**Description**: Locatie van de speler aanpassen.

### Playfield
**URL**: /player/outofbounds

**Method**: GET

**Returns**: True or false.

**Description**: Inzien of speler buiten het speelgebied is.

### Arrestable thieves
**URL**: /player/arrestableThieves/:distance

**Method**: GET

**Returns**: [player_id]

**Description**: Inzien of er boeven in de buurt zijn.

### Arrest thief
**URL**: /player/arrest/:thief_id

**Method**: PUT

**Description**: Boef als gearresteerd door de speler toevoegen.

### Steal loot
**URL**: /player/stolen/:loot_id

**Method**: PUT

**Description**: Buit als gestolen door de speler toevoegen.

### Game
**URL**: /game

**Method**: GET

**Description**: Game inzien.

### Jail
**URL**: /jail

**Method**: GET

**Description**: Gevangenis waar de speler start en terugkeert.

## Message
### GET all messages
**URL**: /message

**Method**: GET

**Description**: Gets all messages from game.

### POST messages
**URL**: /message

**Method**: POST

**Body**: ```{"message": "Dit is een message."
	}```

**Description**: Message aan de lijst toevoegen.
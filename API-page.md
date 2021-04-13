# http://apihuntedsos.herokuapp.com/

### https://www.npmjs.com/package/geolib  
^^Hier kunnen nog wat handige geolib functies staan zoals GetClosestDistance en die ene waarbij je kompas richting enzo krijgt. Is super vet allemaal

## localhost
Clone de repo en check die development-API branch.  
Run de volgende commands in de terminal:  
   - npm install  
   - npm run nodemon  
  
Als het goed is draait je API nu lokaal op http://localhost:3000

## /player
**POST /**  
Maakt een nieuwe player aan en geef die een naam, rol, arrested, en een locatie. Deze mee sturen in de body.  
Voorbeeld body JSON:  
```json
{
    "name": "Jan",
    "role": "Boef"
}
```  
**PUT /location/:id**  
Verandert de locatie van de speler met het opgegeven ID in de url naar de nieuwe locatie. Nieuwe locatie wordt in de body meegegeven.  
Voorbeeld body JSON:
```json
{
    "location": 
    {
        "latitude": 51.0,
        "longitude": 5.0
    }
}
```

**GET /**  
Returnt alle spelers in JSON
  
**GET /distances/:id**  
Returnt alle afstanden van de speler met het opgegeven ID tot de overige spelers. ID wordt in de URL meegegeven.

## /jail
**POST /**  
Maakt een nieuwe gevangenis aan op de locatie die meegegeven is in de body.  
Voorbeeld body JSON:
```json
{
    "location": 
    {
        "latitude": 51.0,
        "longitude": 5.0
    }
}
```  

**PUT /:id**  
Verandert de locatie van de gevangenis met het meegegeven ID in de url naar de nieuwe locatie.
Voorbeeld body JSON:
```json
{
    "location": 
    {
        "latitude": 51.0,
        "longitude": 5.0
    }
}
```  

**GET /**  
Returnt alle jilla's

## /loot
**POST /**  
Maakt een nieuwe loot aan en geef die een naam dmv die te sturen in de body.
Voorbeeld body JSON:  
```json
{
    "name": "Ketting"
}
```  
**GET/**  
Returnt alle loot

## /accesscode
**POST /**  
Maakt een of meerdere nieuwe accesscode(s) aan en geeft die een rol dmv die te sturen in de body.  
Voorbeeld body JSON:  
```json
{
    "amount": 5,
    "role": "Boef"
}
```  

**GET/**  
Returnt alle codes  

**GET/assign/:id**  
Assignt de code (id in param) naar de user die meegegeven is in de body.  
Voorbeeld body JSON:  
```json
{
    "playerId": "606c2cdc5bfb7ad424368bf2"
}
```  
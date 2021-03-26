# Architectuur van de Android applicatie
## Schema
![Architectuur applicatie](https://i.imgur.com/lAQApdA.png)

## Uitleg

### Activities en fragments
Structuur is standaard: activity is de main controller, fragments zijn child controllers daarvan.

### RepeatingTaskService
Code region is te vinden in `ThievesActivity` en `PoliceActivity`. Op dit moment disabled voor `PoliceActivity`: als je die nodig hebt, dan moet de functie _doBindService();_ aangeroepen worden in de onCreate.

**Toevoegen van RepeatingTasks**:
1. Voeg enum naam toe aan `RepeatingTaskName`
2. Voeg methode (call/actie die herhaald moet worden) toe aan onder de comment _//REPEATING TASK METHODS_ in `RepeatingTaskService`
3. Voeg de `RepeatingTaskName` enum toe aan de method _startRepeatingTask(RepeatingTask task);_ in `RepeatingTaskService` de switch statement en call daarin de toegevoegde method (van stap 2).
4. Voeg in de activity (`ThievesActivity` of `PoliceActivity`) in de RepeatingTask toe aan de mBoundService.

Check de method _checkArrested(RepeatingTask task);_ voor een voorbeeld implementatie van het Observable patroon.
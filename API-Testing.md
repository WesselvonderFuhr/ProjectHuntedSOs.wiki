De API testing werkt met een database, deze kan zowel lokaal gebruikt worden als gehost. Lokaal is sneller en dus handig tijdens het schrijven van de tests (let wel op dat alles het ook moet doen op de gehoste db, test dit dus ook voordat je pushed). <br> Je kunt switchen tussen de twee in TestSetup.js. In dit bestand staat ook een before en after funtion, deze worden uitgevoerd voor en na de test. In de before wordt de voorbeeld data die de tests nodig hebben in de db gezet, in de after wordt na de tests de db weer leeg gegooid.
Voor de tests zelf testen we de controllers (en dus niet meer de routes!) op dit moment testen we op de responcecodes (we testen dus elk return path van de functies).

Run de tests met: npm test

voorbeeld:
```
describe('game get game by id ', async function(){
    it('get game 200', async ()  => {
        let game = await Game.findOne();
        let game_id = game.id;
        let result = await GameController.getGameById(game_id);
        expect(result.responseCode).to.equal(200);
    });
});    
```

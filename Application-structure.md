## Application structure

### Cliënt / server flow
De applicatie bestaat uit een aantal pagina's die in elkaar worden gezet met de server. Vanuit `server.js` wordt er een connectie gemaakt met de cliënt waarna er een request kan worden gedaan om een pagina op te halen. Deze request kunnen worden gedaan door een bepaalde route op te vragen die wordt beschreven in het `server.js` bestand. Wanneer deze route niet bestaat kan er een error-pagina worden getoond.

De pagina's zijn opgebouwd uit `.ejs` bestanden die met elkaar worden samengevoegd, wanneer er bijvoorbeeld `includes` in voorkomen, zodat ze als geheel naar de cliënt gaan. De applicatie is op ongeveer de volgende manier opgebouwd:

* server.js
  * /views
    * home.ejs
    * pagina-een.ejs
    * pagina-twee.ejs
    * pagina-drie.ejs
    * pagina-n.ejs
    * /partials
      * head.ejs
      * header.ejs
      * footer.ejs
  * /static
      * /images
        * image.png
      * /styles
        * style.css
      * /scripts
        * script.js

In de `.ejs` bestanden kunnen bestanden die zich bijvoorbeeld in de `static` map bevinden in een `head.ejs` voor styles en `footer.ejs` voor scripts worden gezet. Deze kunnen dan vervolgens met `includes` aan een pagina worden gegeven waarna er in de `server.js` routes kunnen worden aangeroepen die met `res.render` de pagina's tonen.


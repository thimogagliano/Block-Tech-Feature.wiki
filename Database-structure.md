## Database Structure

Bij het maken van de database heb ik ook mongoDB Compass geïnstalleerd. Compass is een handige manier om visuele inkijk te hebben in je database, collections, documents en dergelijken.
In de database heb ik een collection aangemaakt voor de evenementen waar de gebruiker naar kan zoeken, en een collection voor de voorkeuren die de gebruiker invult in de browser. Hieronder is in Compass mijn database te zien en de collection voor "evenementen".
![database-mongodb](https://user-images.githubusercontent.com/94388546/176588426-c5edc0c5-57ad-44e1-8400-849b4885f808.jpg)

De structuur van de documenten bestaat uit een `object` waarin `types` met `values` in staan zoals in bovenstaande afbeelding is te zien. Voor een `type` als "genres" kan er een `value` van een `array` aan worden gekoppeld omdat er op een evenement natuurlijk meerdere soorten muziekgenres worden gespeeld.
In MongoDB worden deze `objecten` als "BSON" opgeslagen wat een binaire vorm van een "JSON" bestand is. In principe bestaan de documents dus uit "JSON" code en zo wordt deze ook opgehaald uit de database.

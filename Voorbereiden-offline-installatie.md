Hier wordt beschreven wat er moet gebeuren om een offline installatie van de Geoide-Composer mogelijk te maken.
Voor onderstaande instructie is aangenomen dat: 
- Windows op C is geïnstalleerd, 
- dat het account waaronder meteor oorspronkelijk is geïnstalleerd "idgis" is,
- dat geoide-composer als een service werkt (en dus ook Meteor en Mongo zijn geinstalleerd)

Zie voor een standaard installatie van geoide-composer op windows de [wiki-pagina](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-op-Windows)

- 7-zip
- mongoDB
# Geoide-Composer
1. Clone de git repo geoide-composer naar de map c:/geoide-composer/meteor
2. Open een commandline, navigeer naar bovenstaande map en voer het commando 'meteor npm install' uit.

# Meteor
Zorg voor een werkende meteor installatie. Deze kan geinstalleerd worden volgens de insctucties van Meteor zelf op [Meteor.com](https://www.meteor.com/install). 

1. Installeer 7zip als dat nog niet is geïnstalleerd. 7zip is nodig ivm lange padnamen in de meteor map die te lang zijn voor Windows Copy, e.d.

2. Pak de map C:\Users\idgis\AppData\Local\\.meteor in, in het bestand meteor-v<versie>.7z. Hier is versie het versienummer van Meteor. Bijvoorbeeld meteor-v1.4.1.1.7z of meteor-v1.8.1.0.7z. Dit versienummer vind je in de map C:\Users\idgis\AppData\Local\\.meteor\packages\meteor-tool. Kies hier de map met het hoogste nummer.
3. (Voeg dit bestand toe aan de juiste release van de geoide-composer.)




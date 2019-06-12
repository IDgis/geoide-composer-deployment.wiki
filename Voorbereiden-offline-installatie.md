Hier wordt beschreven wat er moet gebeuren om een offline installatie van de Geoide-Composer mogelijk te maken.
Voor onderstaande instructie is aangenomen dat: 
- Windows op C is geïnstalleerd, 
- dat het account waaronder meteor oorspronkelijk is geïnstalleerd "idgis" is,
- dat geoide-composer als een service werkt conform de handleiding voor online installatie (en dus ook Meteor en Mongo zijn geinstalleerd). Zie voor een 'online' installatie van geoide-composer op windows de [wiki-pagina](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-op-Windows-'online')

Er zijn uiteindelijk 5 bestanden nodig. 
1. het 7-zip programma: 7z[versieNr].exe
2. het mongo installatie programma: mongodb-win32-x86_64-2008plus-2.6.12-signed.msi
3. configuratiebestanden voor mongo: mongodb-[versieNr].zip
4. een zip-bestand met een geinstalleerde meteor instantie: meteor-[versieNr].zip
5. een zip-bestandvan een geinstalleerde geoide-composer: geoide-composer-installed-[versieNr].zip

De bestanden 1,2 en 3 zijn bestaande bestanden. De twee zip-bestanden van stap 4 en 5 moeten aangemaakt worden.

1. Download en installeer [7-zip](https://www.7-zip.org/) als dat nog niet is geïnstalleerd. 7zip is nodig ivm lange padnamen in de meteor map die te lang zijn voor Windows Copy, e.d.
2. Pak de map ``C:\Users\idgis\AppData\Local\\.meteor`` in, in het bestand ``meteor-[versieNr].zip``. Hier is versie het versienummer van Meteor. Bijvoorbeeld ``meteor-v1.4.1.1.zip`` of ``meteor-v1.8.1.0.zip``. Dit versienummer vind je in de map ``C:\Users\idgis\AppData\Local\\.meteor\packages\meteor-tool``. Kies hier de map met het hoogste nummer.
3. Pak de map ``C:\geoide-composer`` in, in het bestand ``geoide-composer-installed-[versieNr].zip``. Hier is versie het versienummer van de geoide-composer (bv ``geoide-composer-installed-v1.1.2.zip``).
4. Kopieer de bestanden naar c:/geoide-vfp-installatie op de windows test-server. 
5. Pas de wikipagina aan van de offline installatie. Zorg dat alle downloadlinks naar de juiste versie verwijzen. 





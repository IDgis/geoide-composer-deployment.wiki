Hier wordt beschreven wat er moet gebeuren om een offline installatie van de Geoide-Composer mogelijk te maken.
Voor onderstaande instructie is aangenomen dat: 
- Windows op C is geïnstalleerd, 
- dat het account waaronder meteor oorspronkelijk is geïnstalleerd "idgis" is,
- dat geoide-composer als een service werkt (en dus ook Meteor en Mongo zijn geinstalleerd). Zie voor een 'online' installatie van geoide-composer op windows de [wiki-pagina](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-op-Windows-'online')

Er zijn uiteindelijk 5 bestanden nodig. 
1. het 7-zip programma: 7z[versieNr].exe
2. het mongo installatie programma: mongodb-win32-x86_64-2008plus-2.6.12-signed.msi
3. configuratiebestanden voor mongo: mongodb-[versieNr].zip
4. een 7z-bestand met een geinstalleerde meteor instantie: meteor-[versieNr].7z
5. een 7z-bestandvan een geinstalleerde geoide-composer: geoide-composer-installed-[versieNr].7z

De bestanden 1,2 en 3 zijn bestaande bestanden. De twee 7z-bestanden moeten aangemaakt worden.


1. Download en installeer [7-zip](https://www.7-zip.org/) als dat nog niet is geïnstalleerd. 7zip is nodig ivm lange padnamen in de meteor map die te lang zijn voor Windows Copy, e.d.
2. Pak de map ``C:\Users\idgis\AppData\Local\\.meteor`` in, in het bestand ``meteor-[versieNr].7z``. Hier is versie het versienummer van Meteor. Bijvoorbeeld ``meteor-v1.4.1.1.7z`` of ``meteor-v1.8.1.0.7z``. Dit versienummer vind je in de map ``C:\Users\idgis\AppData\Local\\.meteor\packages\meteor-tool``. Kies hier de map met het hoogste nummer.
3. Pak de map ``C:\geoide-composer`` in, in het bestand ``geoide-composer-installed-[versieNr].7z``. Hier is versie het versienummer van de geoide-composer (bv ``geoide-composer-installed-v1.1.2.7z``).

Deze 5 bestanden moeten uiteindelijk op de server komen waar geoide-composer geinstalleerd moet worden.




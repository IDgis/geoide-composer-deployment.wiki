Hier wordt beschreven wat er moet gebeuren om een offline installatie van de Geoide-Composer mogelijk te maken.
Voor onderstaande instructie is aangenomen dat: 
- Windows op C is geïnstalleerd, 
- dat het account waaronder meteor oorspronkelijk is geïnstalleerd "idgis" is,
- dat geoide-composer als een service werkt (en dus ook Meteor en Mongo zijn geinstalleerd)

Zie voor een standaard installatie van geoide-composer op windows de [wiki-pagina](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-op-Windows)

Er moeten 4 zip/7z bestanden gemaakt worden:
1. 7z.zip met het 7-zip programma
2. mongo-2.6.12.7z met de installatie van mongoDB en configuratiebestanden.
3. geoide-composer-installed-v\<versie>.7z met daarin een kopie van een geinstalleerde geoide-composer.
4. meteor-v\<versie>.7z met daarin een geinstalleerde meteor versie.

# Zippen
1. Installeer [7zip](https://www.7-zip.org/) als dat nog niet is geïnstalleerd. 7zip is nodig ivm lange padnamen in de meteor map die te lang zijn voor Windows Copy, e.d. Stop het installatie bestand ook in een zip bestand met de naam 7z.zip.
2. Pak de map ``C:\Users\idgis\AppData\Local\\.meteor`` in, in het bestand ``meteor-v\<versie>.7z``. Hier is versie het versienummer van Meteor. Bijvoorbeeld ``meteor-v1.4.1.1.7z`` of ``meteor-v1.8.1.0.7z``. Dit versienummer vind je in de map ``C:\Users\idgis\AppData\Local\\.meteor\packages\meteor-tool``. Kies hier de map met het hoogste nummer.
3. Pak de map ``C:\geoide-composer`` in, in het bestand ``geoide-composer-installed-v\<versie>.7z``. Hier is versie het versienummer van de geoide-composer (bv ``geoide-composer-installed-v1.1.2.7z``).
4. Pak het installatie bestand van MongoDB (mongodb-win32-x86_64-2008plus-2.6.12-signed.msi) samen met de MongoDB configuratie zip in, in het bestand ``mongo-2.6.12.7z``



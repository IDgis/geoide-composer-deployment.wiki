Voor onderstaande instructie is aangenomen dat Windows op C is geïnstalleerd en dat het account waaronder meteor oorspronkelijk is geïnstalleerd "idgis" is.

1. Installeer 7zip als dat nog niet is geïnstalleerd. 7zip is nodig ivm lange padnamen in de meteor map die te lang zijn voor Windows Copy, e.d.
2. Stop geoide-composer service
3. Pak de map C:\Users\idgis\AppData\Local\\.meteor in, in het bestand .meteor.7z (ivm lange padnamen)
4. Kopieer .meteor.7z naar C:\
5. Pak .meteor.7z uit in C:\\.meteor (Moet o.a. resulteren in het bestand C:\\.meteor\meteor.bat)
6. Hernoem de map C:\Users\idgis\AppData\Local\\.meteor naar C:\Users\idgis\AppData\Local\bak.meteor
6. Voeg C:\\.meteor aan de PATH omgevingsvariable
7. Pas de logon van de geoide-composer service aan naar het local system account
8. Start de geoide-composer service.
9. Controleer of de geoide-composer correct is gestart door de composer admin pagina te openen en de viewer service te herstarten.
10. Indien correct gestart, verwijder dan de map C:\Users\idgis\AppData\Local\bak.meteor mbv 7zip FileManager ivm lange padnamen.
# Energipanel

Väggpanel (iPad) för hemmet: Hem, Energi, Rummen och SELMA. Läser live-data från Home Assistant (Homey via homeyHASS).

Home Assistant hämtar `energipanel.html` härifrån till `/config/www/` via automationen
"Energipanel – hämta ny version från GitHub" (webhook, bara från hemnätverket).
Panelen öppnas på `http://nas-server.local:8123/local/energipanel.html`.

Filen innehåller inga lösenord eller tokens – inloggningen ligger i webbläsaren.

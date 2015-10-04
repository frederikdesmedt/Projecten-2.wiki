# Excel-bestanden importeren
Om Excel-bestanden te importeren moeten deze een bepaald formaat hebben, de eerste niet-lege rij moet namelijk voorzien zijn voor kolomnamen en al de volgende rijen stellen een object voor waarin de data gekoppeld is aan de corresponderende kolomnaam, een voorbeeld:
Markdown | Less | Pretty

| Naam            | E-mail                     | Adres        | Klas  |
| --------------- | -------------------------- | ------------ | ----- |
| Karel De Grote  | karel.de.grote@hotmail.com | Denderhoutem | 2A    |
| Karel De Kleine | karel.de.kleine@gmail.com  | Gent         | 4B    |

Een Excel-bestand kan worden geïmporteerd door naar “**Excel importeren**” te gaan in het hoofdmenu en door het bestand te slepen in de applicatie, of te browsen naar het bestand door middel van de knop in het midden van het scherm.

Wanneer een bestand in de applicatie wordt geplaatst wordt er voor ieder Excel-blad een klein scherm gemaakt. Hierin wordt er meer info gegeven over het blad en probeert de applicatie te raden waarin de tabel thuis hoort (een tabel van leerlingen hoort bv. bij de gebruikers), _pas dit aan indien nodig_.

Wanneer u (rechts onderaan) op volgende klikt krijgt u een nieuw overzicht te zien (voor ieder Excel-blad), waarin de inhoud van het bestand wordt getoond. Bovenaan ziet u bij iedere kolom een gok van de applicatie waar de inhoud mee te maken heeft (bv de kolom “Naam leerling”, zal hij koppelen aan het veld “Naam”), _pas dit aan indien nodig en ga naar volgende_.

Wanneer u dit gedaan hebt voor ieder blad wordt de data automatisch correct geïmporteerd en in de achtergrond weggeschreven naar de database.

Bij het toevoegen van leerlingen zal er gekeken worden naar het stamboeknummer, als deze overeen komt met het stamboeknummer van iemand die al in de database zit, zullen de gegevens automatisch geupdated worden in plaats van een nieuwe gebruiker toe te voegen.
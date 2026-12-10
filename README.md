Product Manager

En webbapplikation för produkthantering byggd med Node.js, Express, JavaScript och SQLite

Funktioner

-Visa alla produkter.
-Lägga till nya produkter.
-Uppdatera produkter via API.
-Radera produkter.
-Spara produkter i en SQLite-databas.

Tekniker

-HTML
-CSS
-JavaScript
-Node.js
-Express
-SQLite med better-sqlite3

Installation

1.Klona projektet från GitHub
2.Öppna projektmappen i terminalen
3.Installera beroenden:
    npm install

Databas

SQLite-databasen och tabellen skapas automatiskt när applikationen startas.
SQL-strukturen finns även i database/schema.sql.

Starta applikationen

Starta applikationen med:
    npm start

Öppna sedan webbläsaren på:

http://localhost:3000


Utveckling

För att starta applikationen med Nodemon under utveckling, kör:
    npm run dev
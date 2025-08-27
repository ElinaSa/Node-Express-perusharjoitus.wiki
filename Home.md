# Alkutoimet
Asennetaan node.js-ympäristö, jollei sitä ole koneessa ennestään. Lataus tapahtuu osoitteesta: http://nodejs.org/en. Visual Studio Codeen voi lisätä Node-projekteja varten **npm Intellisense** -laajennuksen, joka helpottaa komentojen kirjoittamista. Projektia varten luodaan repositorio GitHubiin. Repositorioon luodaan **gitignore**-tiedosto, jonka malliksi valitaan Node. 

Kun repositorio on kloonattu paikalliselle koneelle, luodaan `package.json`-tiedosto, joka sisältää sovelluksen perustiedot ja listaa asennetut kirjastot. Luonti tapahtuu komennolla `npm init`. Esimerkkisovellus tallennetaan nimellä `app.js`(huomaa, että tämä kirjoitettava oletuksen tilalle) ja sitä varten asennetaan **express**- ja **express-handlebars**-kirjastot:

`npm install express`
`npm install express-handlebars`

Jotta palvelinta ei tarvitse jatkuvasti käynnistää koodimuutosten jälkeen, voi asentaa **nodemon**-sovelluksen komennolla `npm install nodemon`, tarvittaessa komennon perään voi lisätä argumentin `-g`, jolloin laajennus on käytettävissä kaikissa Node-projekteissa. 

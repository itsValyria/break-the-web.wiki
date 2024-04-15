# 📅 15-04-2024 | Onderzoeken website

Ik heb voor deze opdracht de website van mijn werkgever onderzocht, namelijk de website van het [Antoni van Leeuwenhoek Ziekenhuis](https://www.avl.nl/).

## Performance Test & Internet snelheid

### Lighthouse Test

Eigenlijk zie je meteen dat na het uitvoeren van de performance test door middel van Lighthouse het AVL best goed scoort, behalve op het gebied van ```CLS```! Die is helemaal rood en heel laag. Dit betekent dat er onwenselijke content shifting plaatsvindt. 

![image](https://github.com/itsValyria/break-the-web/assets/76444716/fcbfdefe-bdac-4abc-a8ae-cc0d760ae26e) 

Ik heb daarom een test gedaan door een performance recording te doen, en toen de pagina te refreshen. Hier kon ik door zien dat er inderdaad wat lay-out shifting plaatsvindt. Er gebeurd wel iets raars, hij geeft wat headers (wat trouwens spans zijn, foei!) aan, maar ook de gehele body (of een class die de hele body selecteert.) Bij het reloaden van de pagina zie ik fysiek niks verschuiven, maar toch geeft de performance test dit wel aan. Mogelijk gebeurd de content shifting onderaan de pagina, wat niet in beeld is. Een andere verklaring kan ik nog niet vinden....

![image](https://github.com/itsValyria/break-the-web/assets/76444716/30a90c3b-a45a-43a6-86f8-ec2f4e36190c)

### Mogelijke manieren om dit op te lossen zijn:
* Geef een vaste width en height op afbeeldingen en video's. Dit spreekt wel een beetje voor zich inmiddels toch..? ;)
* Pre-load fonts en optimaliseer ze, je wil niet dat je eerst de fallback font ziet en daarna ineens het bedoelde font. Dit kun je doen door ```rel="preload"``` te gebruiken in de link in de HTML.
* Reserveer ruimte voor dynamische inhoud, zodat inhoud niet later verschuift als iets inlaadt. Bijvoorbeeld door containers met een vaste width/height, of placeholders.

### Bronnen

- [Optimize CLS](https://web.dev/articles/optimize-cls)
- [Preload Web Fonts](https://web.dev/articles/codelab-preload-web-fonts)

## Kleuren/kleurenblindheid

### Lighthouse Test
Ik heb een Lighthouse test gerund voor accessibility, die test natuurlijk meer dan alleen kleur maar voor nu kijken we daar even naar. AVL maakt gebruik van een donkerrode accentkleur, wat zoals verwacht, door de Lighthouse test komt.

![image](https://github.com/itsValyria/break-the-web/assets/76444716/a59b827b-0b48-4fd6-bb51-d546fb9acdbf)
![image](https://github.com/itsValyria/break-the-web/assets/76444716/39a47abd-258f-4169-954d-4f4f9bde0237)

Ook voor kleurenblinde mensen werkt deze kleur, omdat de achtergrond wit is. Voor mensen met heftige kleurenblindheid kan rood onscheidbaar zijn van zwart, maar als de tekst zwart is kunnen zij het nog wel lezen. Wat betekent dat de site goed leesbaar is.

### Wat als hij de kleur niet kan vinden?

De componenten met een accentkleur zijn gewoon aangeduid met een hex color, geen variable. Dit zal dus al weinig problemen geven. Als je toch deze hex color uit zet, word de tekst de standaardkleur, een donkere grijs. <br>
![image](https://github.com/itsValyria/break-the-web/assets/76444716/434d5722-a466-4617-a44c-68e56e7f5e0b)

Als je dan de kleur die daar op staat weer uit zet, krijg je zwart, dit is de standaardstyling die de browser mee geeft. De website blijft dus altijd leesbaar. Jeej! <br>
![image](https://github.com/itsValyria/break-the-web/assets/76444716/0b918feb-1877-4725-862d-3a79a89de5d2)

### Bronnen
- [Web Aim Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Color Vision Details](https://accessibility.psu.edu/color/colorvisiondetails/)

## Javascript

### Uizetten JavaScript

Ik heb JavaScript uitgezet, en kwam de volgende problemen tegen:
- De navigatie werkt helemaal niet meer, terwijl deze wel te zien is en cruciaal is.
- Het knopje om van taal te wisselen werkt helemaal niet meer, terwijl deze wel te zien is
- De plattegrond en virituele tour werken niet, maar dit geeft hij wel duidelijk aan. Wel lelijk.

![image](https://github.com/itsValyria/break-the-web/assets/76444716/f27ebf79-b579-4526-be6d-26df8a162d09)

### Mogelijke manieren om dit op te lossen zijn:

- Zorg dat als de JavaScript niet werkt de navigatie niet in een hamburger menu zit, maar teminste als lijst gedisplayed wordt. Nu kan je helemaal niet navigeren. Bijvoorbeeld door @supports?
- Zorg dat als het knopje van de taal veranderen niet werkt, je hem ook niet ziet. Dit werkt alleen maar verwarrend. Bijv met een ```addEventListener 'DOMContentLoaded'``` ??


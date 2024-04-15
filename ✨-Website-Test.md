# 📅 15-04-2024 | Onderzoeken website

Ik heb voor deze opdracht de website van mijn werkgever onderzocht, namelijk de website van het [Antoni van Leeuwenhoek Ziekenhuis](https://www.avl.nl/).

## Performance Test & Internet snelheid

### Lighthouse Test
![image](https://github.com/itsValyria/break-the-web/assets/76444716/fcbfdefe-bdac-4abc-a8ae-cc0d760ae26e) 

Eigenlijk zie je meteen dat na het uitvoeren van de performance test door middel van Lighthouse het AVL best goed scoort, behalve op het gebied van ```Cumulative Layout Shift (CLS)```! Die is helemaal rood en heel laag. Dit betekent dat er onwenselijke content shifting plaatsvindt. 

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

### Mogelijke manieren om dit op te lossen zijn:

### Bronnen

## Javascript

### Lighthouse Test

### Mogelijke manieren om dit op te lossen zijn:

### Bronnen
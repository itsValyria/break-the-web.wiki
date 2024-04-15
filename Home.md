# 📅 15-04-2024 | Onderzoeken features

## 1. Performance test & Internet snelheid
Een performance test zoals Lighthouse of PageSpeed Insights is eigenlijk zoals een snelheidsmeter voor websites. Het kijkt naar dingen zoals hoe snel je site laadt en hoe soepel het werkt. Het helpt developers om te testen of hun site snel genoeg is en of er dingen zijn die ze kunnen verbeteren voor een betere ✨ User Experience ✨!

### Metrics
Een performance test zoals bijvoorbeeld Lighthouse kijkt naar de volgende metrics:

1. **10% First Contentful Paint (FCP):** Geeft aan hoe snel gebruikers inhoud zien na het openen van de pagina.
2. **10% Speed Index (SI):** Meet hoe snel de inhoud van een pagina zichtbaar wordt.
3. **25% Largest Contentful Paint (LCP):** Meet de laadtijd van het grootste contentelement.
4. **25% Cumulative Layout Shift (CLS):** Evalueert de visuele stabiliteit van een pagina door onverwachte layoutverschuivingen te meten.
5. **30% Total Blocking Time (TBT):** Meet de totale tijd dat de hoofdthread van de pagina geblokkeerd is voor input.

### Hoe kan je elke metric verbeteren?

1. **First Contentful Paint (FCP):** Zorg ervoor dat de belangrijkste delen van je pagina snel zichtbaar worden, zoals belangrijke tekst of afbeeldingen. Vermijd grote elementen die het laden vertragen.
2. **Speed Index (SI):** Maak je pagina's lichter door afbeeldingen te optimaliseren (compressen) en onnodige scripts/code te verwijderen. Hoe sneller de pagina opbouwt, hoe beter! ✨
3. **Largest Contentful Paint (LCP):** Optimaliseer de laadtijd van grote content, zoals afbeeldingen of video's. Comprimeer foto's!!
4. **Cumulative Layout Shift (CLS):** Houd je layout stable terwijl de pagina laadt. Voorkom dat elementen verschuiven terwijl de gebruiker ermee bezig is, zodat ze niet per ongeluk op de verkeerde knop drukken. Zo frustrerend!
5. **Total Blocking Time (TBT):** Voorkom dat je pagina vastloopt door zware functies. Optimaliseer je code!

### Bronnen
- [Lighthouse Performance Score Metrics](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring#metric-scores)

## 2. Afbeeldingen



## 3. Custom fonts/icon fonts



## 4. Kleur & kleurenblindheid



## 5. Muis/Trackpad



## 6. JavaScript

### Wat als Javascript niet werkt?

- Interactieve elementen zoals knoppen en formulieren werken niet meer, dus je kunt niet klikken of iets invullen.
- Dynamische inhoud zoals pop-ups en carrousels worden niet geladen, dus je mist mogelijk belangrijke informatie.
- Formulieren worden niet gevalideerd, dus je kunt per ongeluk onjuiste gegevens verzenden.
- Geen coole visuele effecten zoals animaties of hover-effecten, dus de site ziet er misschien een beetje saai uit.
- Moderne webapplicaties met geavanceerde functies zoals kaarten of online betalingen werken mogelijk helemaal niet.

### Hoe kun je je website zo goed mogelijk laten werken zonder JavaScript?

Als je je website wilt laten werken zonder JavaScript, moet je teruggaan naar de basis. Zorg ervoor dat alle links, knoppen en formulieren enz werken zonder dat er JavaScript nodig is. Houd het simpel en vermijd fancy dynamische effecten. Focus op een goede structuur en duidelijke navigatie/ui, zodat gebruikers gemakkelijk kunnen vinden wat ze zoeken. En vergeet niet om te testen!!! Om dit te bereiken kun je gebruik maken van Progressive Enhancement:

**HTML (Laag 1 - Basisfunctionaliteit):**
Zorg ervoor dat de HTML-structuur van je website solide is en alle essentiële inhoud bevat.
Gebruik semantische HTML-elementen voor navigatie, inhoud en formulieren, zodat de website toegankelijk is en goed werkt zonder opmaak.

**CSS (Laag 2 - Visueel):**
* Verbeter de visuele presentatie van je website met CSS, maar zorg ervoor dat de inhoud nog steeds begrijpelijk en toegankelijk is zonder opmaak.
* Maak gebruik van CSS voor het stylen van tekst, lay-out, kleuren, en dingen als hovers etc.

**JavaScript (Laag 3 - Optionele enhancements - The fun stuff):**
* Voeg optioneel JavaScript toe om de gebruikerservaring te verbeteren en interactieve functies toe bouwen.
* Gebruik JavaScript voor het implementeren van dynamische elementen zoals modale vensters, dropdown-menu's en carrousels, maar zorg ervoor dat de basisfunctionaliteit van de website nog steeds werkt zonder JavaScript.

### Bronnen 
[Wat is progressive enhancement?](https://accessify.cloud/nl/resources/blog/20230324-wat-is-progressive-enhancement-en-is-deze-theorie-nog-van-belang-in-2023/)

## 7. Content/Ad blockers
 
Adblockers kun je gebruiken om advertenties en tracking cookies in de webbrowser te blokkeren. 
De populariteit van ad-blockers is de afgelopen drie jaar snel gestegen. Volgens GlobalWebIndex gebruikt momenteel al 47% van alle internetgebruikers wereldwijd ad-blockers.
 
### Mogelijke problemen
 
- Een bijeffect van ad-blockers is dat ze niet alleen advertenties, maar ook Google Analytics blokkeren. Dit kan een probleem worden als je afhankelijk bent van Google Analytics. Als je 10 tot 30 procent van je data mist kan dit invloed hebben op het optimaliseren van je online advertenties en waar je budgetten voor gebruikt.
- Door adblockers hebben websites minder advertentie-inkomsten.
- Soms kom je met een adblocker simpelweg niet op een website. Je moet hem eerst uitzetten voordat je de website kan bezoeken.
- Soms blokkeert een adblocker bepaalde delen van een website, zoals tekst, afbeeldingen of video's, waardoor ze niet correct worden weergegeven in je browser. Om deze website toch te kunnen bekijken zoals bedoeld, kun je deze toevoegen aan de uitzonderingslijst van je adblocker.
- Sommige ad- en content blockers kunnen scripts en trackingcodes blokkeren die worden gebruikt voor het laden en bijhouden van de website. Dit kan de laadtijd van de website vertragen.
- Als bepaalde scripts of trackingcodes worden geblokkeerd, kan dit leiden tot inconsistentie in de functionaliteit van de website, zoals het niet correct werken van formulieren, interactieve elementen of ingebouwde functies.
 
### Hoe kan je dit testen?
 
Je kan de impact van adblockers testen door er zelf een te gebruiken op je gekozen website.
 
1. **Download een adblocker** naar keuze en ga naar je website
2. **Controleer advertenties en content:** Kijk of er advertenties of andere content zijn die normaal gesproken door adblockers worden geblokkeerd. Let op ontbrekende advertenties, banners, pop-ups of andere elementen die mogelijk niet worden weergegeven.
3. **Controleer functionaliteit:** Test de functionaliteit van de website, zoals interactieve elementen, formulieren, video's en andere ingebouwde functies. 
4. **Meet de laadtijd van de website met en zonder de ad- en content blockers ingeschakeld.** Met bijvoorbeeld Pagespeed Insights.
 
### Bronnen
 
- [De toenemende impact van ad-blockers voor Google Analytics](https://www.emerce.nl/achtergrond/ad-blockers-google-analytics)
- [Wat is een Adblocker?](https://www.consumentenbond.nl/internet-privacy/wat-is-een-adblocker)

# 📅 15-04-2024 | Onderzoeken website

Ik heb voor deze opdracht de website van mijn werkgever onderzocht, namelijk de website van het [Antoni van Leeuwenhoek Ziekenhuis](https://www.avl.nl/).

### Performance Test & Internet snelheid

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
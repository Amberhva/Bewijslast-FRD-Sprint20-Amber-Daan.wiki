# 4.1.1 Je richt projecten efficiënt en effectief in volgens de development-lifecycle en houdt rekening met de beschikbare tijd.
## Amber 4.1.1
### Asana
Binnen FRD maken we gebruik van het programma Asana voor het beheren van projecttickets. Het takenbord is verdeeld in drie teams: Custom Team, Accessibility Team en Support Team. Ik maak deel uit van het Custom Team. Momenteel werk ik aan drie verschillende componenten van de nieuwe FRD-website en een ontwerp bouwen voor de Crelo website, dus de meeste van mijn tickets zijn hierop gericht.

### Labelen
Als er een ticket wordt aangemaakt, houden we eigenlijk rekening met een aantal dingen; de prioriteit van de ticket, moeilijkheidsgraad, hoever we zijn met de ticket (to be started, on-track, at risk, off track) en de hoeveelheid tijd dat je denk dat het gaat kosten. Dit zijn de labels wat verplicht ingevuld moet worden wanneer er een nieuwe ticket wordt aangemaakt. Zo weet het hele team wat de voortgang is. Zie afbeelding 1 hieronder:

_Afbeelding 1_
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112861033/1a4d04f5-8041-4f75-bcbf-1e8aed3e8591)

### Check
Wanneer een ticket is afgerond, verplaats je het naar 'Waiting for check by Team Lead'. Vervolgens bespreek je samen met de Team Lead van het Custom Team wat je hebt gedaan en hoe je het hebt uitgevoerd. Als alles in orde is, wordt het ticket naar 'Done' verplaatst.

### Voltooide tickets
Dit is een overzicht van al mijn voltooide tickets. Hoewel mijn taken mogelijk niet volledig en strikt volgens de development-lifecycle zijn ingedeeld, zijn de verschillende fases wel terug te zien. Ik mocht werken aan drie verschillende componenten voor de nieuwe FRD website. Deze zijn al ontworpen door de UI/UX Designer, dus mocht ik meteen door naar de bouwfase. Nadat ik klaar was met het bouwen (componenten eerst statisch bouwen), mocht ik de componenten integreren binnen Storyblok, dus ging ik daarna door naar de integratie fase. Zie afbeelding 2 hieronder:

_Afbeelding 2_
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112861033/bed78f56-e88f-4fbd-8539-4ab0e51ad0e2)

## Daan 4.1.1
### Asana

Bij FRD maken wij gebruik van Asana. Asana kan je gebruiken om taken uit te delen naar mensen binnen je team, Asana lijkt ook heel erg op github projects dat wij voor school gebruiken. Met asana kan je dan dus makkelijk een bord aan maken en bekijken. Wij houden hier bijvoorbeeld ook gemakkelijk mee bij hoelang wij denken bezig te zijn met een opdracht, wanneer het af zou moeten zijn en hoe hoog de prioriteit. Bij FRD hebben wij nu 3 borden staan voor alle teams, namelijk accessibility, customs en support. Ik ben voornamelijk bezig geweest in het accessibility team, maar ik heb ook meerdere tickets gehad in het customs team. Hieronder heb ik een foto geplaatst van hoe het team bord eruit ziet van het accessibility team. Dit bord gaat niet via de DLC, dus moet ik zelf bij houden in welke fase het zit. In de foto zit dan bijvoorbeeld de ticket dat ik een website moet testen op toegankelijkheid, dit behoort dan natuurlijk in de test fase van dit project. Ook staat hier een ticket over het bespreken van verdere mogelijkheden wat betreft een dashboard, dit hoort dan weer in de analyse fase.

![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/97746d91-c46f-451b-9445-35ac6ba76802)

### Labels
Hier bij FRD gebruiken wij ook dan labels om het makkelijker te maken om de voortgang van taken te plannen. Hierin staat dan vooral hoelang wij denken hiermee bezig te zijn, hoe belangrijk dit is en of het nog on track is.

![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/b718ce56-843a-4208-ba68-208f3f02a88e)


### Asana planning accessdash
Hieronder staat de planning voor de accessdash die ik heb gemaakt. deze planning is alleen de develop fase uit de DLC. Wegens gebrek aan tijd is dit ook een korte versie van de laatste 3 weken
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/7fee25e8-bb1c-4094-b0af-bd5a38023117)

# 4.1.2 Je combineert principes, conventies en best-practices op het gebied van frontend, interface design en vormgeving en zet deze flexibel en onderbouwd in.
## Amber 4.1.2
### Teamcursors component
Een van de lastigste componenten waar wat JS bij kwam kijken was zeker het TeamCursors component. Dit is een component wat is ontworpen door mijn Teamlead Rowin. Zie hieronder het ontwerp:

<img src="https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112861033/c1d19560-83f2-4bb6-b43c-8bb297009027" width="800" height="350">

### Wat te doen?
Toen ik deze nieuwe taak kreeg, hebben Rowin en ik samen even gezeten om het idee te bespreken en de plannen ervoor. Dit is wat we hadden besproken:
* De cursors moeten elk een eigen animatie hebben
* Wanneer de cursor van de gebruiker in de sectie komt, zou het tof zijn als de cursor in de blauwe cursor veranderd met de tekst 'You?'
* De cursors moeten uiteindelijk dynamisch gemaakt worden zodat wanneer er iemand toegevoegd moet worden, de persoon een kleur kan kiezen.
* Uiteraard responsive zijn

### Aan de slag
Ik ben als eerste aan de slag gegaan met de opmaak van de tekst. Kort daarna ben ik aan de slag gegaan met het bouwen van de cursors. Dit moest ik eerst statisch bouwen dus ik heb de 7 svg's geëxporteerd uit Figma en ze geplaatst binnen het project. Ik heb aan de hand van de ```@keyframes``` eerst de animaties gemaakt voor elke svg. Elke svg bewoog anders waardoor het leek alsof het team hun eigen cursor aan het bewegen is op de website. 

### Scroll-animation
Dit vond ik er persoonlijk druk uitzien dus probeerde ik naar een andere oplossing te zoeken wat past bij de nieuwe FRD website. Ik heb me ingeschreven voor verschillende frontend design & development nieuwsbrieven en in eentje werd er geschreven over een scroll-animation. Dit leek me perfect voor de nieuwe website en ben ook meteen onderzoek gaan doen naar hoe ik dit zou kunnen bouwen. Ik kwam terecht op een artikel van CSS-Tricks waar er een scroll-animation werd laten zien. Dit was precies waar ik naar zocht. Ik heb voordat ik het heb toegepast binnen het project, eerst een test versie gebouwd op CodePen. Nadat ik dit werkend heb gekregen heb ik het toegepast binnen het project. Zie hier het artikel: [Scroll Animation - CSS Tricks](https://css-tricks.com/books/greatest-css-tricks/scroll-animation/). En zie hieronder de code:

### Javascript code scroll animation

```js
// Deze functie wordt uitgevoerd wanneer het component is ingeladen
    onMount(() => {
        // Hier word er een eventlistener toegevoegd aan het window object voor het "scroll" event
        // Telkens wanneer er wordt gescrolld, zal de functie worden uitgevoerd
        window.addEventListener(
            "scroll",
            () => {
                // Hier word een CSS variabele genaamd "--scroll" op het body element van de pagina gezet,
                // deze variabele zal worden gebruikt om de scrollpositie bij te houden
                document.body.style.setProperty(
                    "--scroll",
                    //  Dit berekent de scrollpositie als een percentage van hoe ver de pagina is gescrolld 
                    // in verhouding tot de totale hoogte van de pagina
                    window.scrollY / (document.body.offsetHeight - window.innerHeight) 
                );
            },
            false
        );

        // Hier word de eventlistener verwijderd
        return () => {
            window.removeEventListener("scroll", window);
        };
```

### CSS Code voor de animatie
```css
.cursor-item:nth-of-type(3) {
            position: absolute;
            animation: SVGAnimation1 1s ease-in-out infinite;
            animation-play-state: paused;
            animation-delay: calc(var(--scroll) * -2s);

            animation-iteration-count: 1;
            animation-fill-mode: both;

            svg {
                display: block; 
            }

            span {
                color: var(--color-black);
                font-weight: 500;
                display: inline-block; 
                border-radius: 0.4em; 
                padding: 0.3em 0.7em; 
                box-sizing: border-box; 
                white-space: nowrap; 
                margin-left: 0.8em; 
            }

//Animations
@keyframes SVGAnimation1 {
        from {
            transform: translateX(-50%) translateY(-50%);
        }
        50%, 100% {
            transform: translateX(-25em) translateY(5em);
        }
    }
```

## Daan 4.1.2

# 4.1.3. Je bewaakt de belangen van de eindgebruiker bij het realiseren van een oplossing voor een opdrachtgever.
## Amber 4.1.3
### Toegankelijkheid
Zoals eerder vermeld is toegankelijkheid binnen FRD een prioriteit. Alles wat er word gebouwd moet toegankelijk zijn voor iedereen. Ik kreeg recent de taak om een carousel te gaan maken voor de homepagina van de nieuwe FRD website. Het carousel laat de blogs zien die door FRD zijn geschreven. Ik heb dus gevraagd aan mijn teamlead of ik hier een library voor mocht gaan gebruiken. Hier had ik goedkeuring voor gekregen. Maar ondanks dat carousels erg handig zijn om de inhoud van een website in beperkte ruimte weer te laten geven, zijn er vaak ernstige toegankelijkheidsproblemen.

### Onderzoek
Toen kwam ik uit op een library genaamd Splide. Splide is een library wat ernaar streeft om de toegankelijkheid te verbeteren, zodat iedereen gebruik kan maken van een carousel. Hoe perfect is dat nou voor FRD. 

### Splide bevindingen
Na wat onderzoek te hebben gedaan, kwam ik uit op een aantal dingen wat Splide zo toegankelijk maakt:
* Splide v4 voldoet aan het W3C Carousel Design Pattern en bevat een Live Region die screenreaders de inhoud laat lezen wanneer dia's veranderen
* Je hebt de keus om een basis of tab-carousel te implementeren
* De container om de carousel heen informeert hulpmiddelen (bijv. screenreader) dat het carousel deel uitmaakt van de hoofdinhoud
* Er is een toetsenbord interactie
* Splide bevat focusstijlen voor de pijlen, paginering en thumbnails om de focus-indicator zichtbaar te maken voor toetsenbordgebruikers.
* Dia's die niet volledig zichtbaar zijn worden verborgen door het aria hidden attribuut te gebruiken
* Splide wijst de juiste attributen toe aan carrousel-elementen. Voeg toegankelijke namen en vertaalde teksten toe voor gebruikers.

## Daan 4.1.3
### Onyx stress test
Onyx is een app waar wij bij FRD aan werken, in deze app kan je als student zijnde feedback vragen aan je docenten/studenten en contact met hun opnemen. Bij FRD hebben wij hier lang aan gewerkt en zijn wij in een test fase terecht gekomen, hiervoor zijn wij met z'n alle gaan zitten en hebben wij zoveel mogelijk bugs gezocht en deze met elkaar gedeeld zodat deze voor de eerste release gefixed zou kunnen worden.

![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/94d20e1a-55a9-4250-a88f-1df33a5dfcf9)
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/2807a6d0-2d97-43e5-ac06-260344b5ccc4)

### Lead accessibility nieuwe website
Tijdens het maken van de nieuwe website was ik samen met mijn stagebegelijder de lead in accessibility. Dit hield in dat wij samen soms gingen kijken naar de website en hoe deze verbeterd zou kunnen worden op gebied van toegankelijkheid. Dit kwam dan neer op dat ik bijvoorbeeld ging kijken naar hoe de website reageerd op screen readers, of de tekst goed te lezen was en of alle images wel alt teksten hadden. Een probleem die ik hieruit heb gevonden is dat de font kleur van de tekst soms niet goed te lezen was op bepaalde momenten door de achtergrond. Deze dingen hebben wij vervolgens aan kunnen passen zodat wj op niveau AA kunnen blijven.

### Wcag check op nieuwe website
Op de nieuwe website heb ik 2 keer een WCAG check gedaan, 1x op de scan pagina en 1x op die nieuwe home page. Deze tests heb ik gedaan door de hele WCAG langs te gaan en te kijken of wij voldoen aan A & AA. Op de scan pagina waren er een paar puntjes die nog aangepast moesten worden, de tekst was namelijk niet goed leesbaar met de achtergrond & er waren een paar knoppen die niet goed werkte met een screen reader. Op de home pagina waren er echt bijna geen errors omdat wij bij FRD een stuk meer letten op toegankelijkheid. Er waren alleen een paar knoppen die nog niet helemaal lekker gingen met een screen reader en 2 images die de alt tekst niet helemaal lekker uit storyblok haalden. Deze issues hebben wij dan vervolgens gefixed zodat de website live kon op 31 juni.
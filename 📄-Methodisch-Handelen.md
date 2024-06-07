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
* De cursors moeten uiteindelijk dynamisch gemaakt worden zodat wanneer er iemand toegevoegd wilt worden, de persoon een kleur kan kiezen.

### Aan de slag
Ik ben als eerste aan de slag gegaan met de opmaak van de tekst. Kort daarna ben ik aan de slag gegaan met het bouwen van de cursors. Dit moest ik eerst statisch bouwen dus ik heb de 7 svg's geëxporteerd uit Figma en ze geplaatst binnen het project. Ik heb aan de hand van de ```@keyframes``` eerst de animaties gemaakt voor elke svg. Elke svg bewoog anders waardoor het leek alsof het team hun eigen cursor aan het bewegen is op de website. 

### Scroll-animation
Dit vond ik er persoonlijk druk uitzien, dus probeerde ik naar een andere oplossing te zoeken die past bij de nieuwe FRD website. Ik heb me ingeschreven voor verschillende nieuwsbrieven over frontend design & development, en in één daarvan werd geschreven over een scroll-animatie. Dit leek me perfect voor de nieuwe website, dus ben ik meteen onderzoek gaan doen naar hoe ik dit zou kunnen bouwen. Ik kwam terecht op een artikel van CSS-Tricks waarin een scroll-animatie werd getoond. Dit was precies waar ik naar op zoek was. Voordat ik het echter binnen het project heb toegepast, heb ik eerst een testversie gebouwd op CodePen en aan mijn Teamlead laten zien. Natuurlijk om te controleren of hij het ook een tof en passend idee vond. Nadat ik goedkeuring had gekregen om het toe te passen, heb ik het binnen het project gebouwd. Zie hier het artikel: [Scroll Animation - CSS Tricks](https://css-tricks.com/books/greatest-css-tricks/scroll-animation/). En zie hieronder de code:

### Javascript code scroll animation
Als het component wordt ingeladen, word er een event listener toegevoegd aan de window. Deze functie berekend de scrollpositie als een percentage van de totale paginahoogte en word opgeslagen in een css variabele genaamd '--scroll' op het body element. Uiteindelijk wordt de event listener verwijderd wanneer het component niet meer aanwezig is op de pagina en word er geen code meer uitgevoerd.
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

### SCSS Code voor de animatie
In de onderstaande code zie je het component nadat ik het dynamisch heb gemaakt. Het zoekt naar het derde div-element met de class 'cursor-item'. Ik heb dit div-element een animatie gegeven, zodat de animatie wordt afgespeeld wanneer er wordt gescrolld. De animatie is gepauzeerd, omdat we willen dat deze pas begint wanneer er daadwerkelijk wordt gescrolld.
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

### Cursor gebruiker veranderen in een div
Dit vond ik ook erg tricky. Ik moest dus de cursor van de gebruiker veranderen in een div die er net zo uitzag als de andere cursors, maar dan met 'You?'. Dit gebeurd alleen wanneer de cursor van de gebruiker in de section is. Als de gebruiker de section verlaat, dan veranderd de cursor weer naar een normale cursor. Ik wist niet hoe ik dit moest aanpakken en heb dus om hulp gevraagd aan mijn collega Rowin. Hij is mijn Teamlead en weet veel van JS. Hij had me vervolgens uitgelegd dat ik met on:mousemove iets kan doen en heeft me ook een voorbeeld project laten zien wat hij had gemaakt voor school. Dit gaf me een beter inzicht. 

### CodePen gevonden
Ik heb gezocht op het internet en heb uiteindelijk een CodePen gevonden die de cursor positie berekend en dit ook laat zien. Zie hier: [Get current mouse position with Javascript](https://codepen.io/ahmedbnabouelezz/pen/wvWZWjO). Deze code heb ik gebruikt omdat dit ook precies is wat ik nodig had. Zie onderstaande code:

### Javascript code positie muis verkrijgen
In deze functie controleer ik eerst of er al een animatieverzoek was. Als dat zo was, annuleerde ik het om te voorkomen dat er te veel verzoeken tegelijk werden uitgevoerd. Daarna maakte ik een nieuw animatieverzoek met requestAnimationFrame.

Binnen dit verzoek haalde ik de X- en Y-coördinaten van de positie van de cursor op. Vervolgens selecteerde ik het element met de ID 'you' en stelde ik de top en left CSS-style van dat element in op de Y- en X-coördinaten van de cursor. Op deze manier beweegt het element 'you' altijd met de cursor over de pagina.

```js
// Variabele om het ID van het animatieverzoek bij te houden
    let requestId; 
    // Functie om de positie van de muis te verkrijgen
    function getCursor(event) { 
        if (requestId) {
            cancelAnimationFrame(requestId); // Als er al een animatieverzoek is, annuleer het dan
        }
        requestId = requestAnimationFrame(() => { // Maak een nieuw animatieverzoek
            let x = event.clientX; // X-coördinaat van de muispositie op het scherm
            let y = event.clientY; // Y-coördinaat van de muispositie binnen het viewport

            const infoCard = document.getElementById('you'); // Haal het element op met de id 'you'
            infoCard.style.top = (y + 0) + "px"; // Stel de 'top' CSS-stijl in op de Y-coördinaat van de muis
            infoCard.style.left = (x + 0) + "px"; // Stel de 'left' CSS-stijl in op de X-coördinaat van de muis
        });
    }
```

### Javascript code cursor alleen veranderen binnen de section
Ik begon met het definiëren van een variabele genaamd cursorEffectSection buiten de onMount-functie, zodat ik deze binnen de functie kan gebruiken.

Binnen de onMount-functie, die wordt uitgevoerd wanneer de component is ingeladen, selecteer ik eerst het element met de ID 'cursor-effect'. Daarna voeg ik event listeners toe voor wanneer de cursor de section binnenkomt en verlaat.

Wanneer de muis de sectie binnenkomt, verander ik de opacity van een ander element met de ID 'you' naar 1, wat betekent dat het zichtbaar wordt. En wanneer de muis de sectie verlaat, verander ik de opacity van hetzelfde element naar 0, waardoor het weer onzichtbaar wordt.

```js
// Definieer de variabele buiten de onMount
    let cursorEffectSection;

    // Voer de code uit wanneer de component is ingeladen
    onMount(() => {
        // Selecteer het element met de id 'cursor-effect' nadat de component is ingeladen
        // cursorEffectSection = document.getElementById('cursor-effect');

        // Voeg een event listener toe voor wanneer de muis de sectie binnenkomt
        cursorEffectSection.addEventListener('mouseenter', () => {
            // Selecteer het element met de id 'you'
            const youElement = document.getElementById('you');
            // Verander de opacity van het 'you'-element naar 1 wanneer de muis de sectie binnenkomt
            youElement.style.opacity = 1;
        });

        // Voeg een event listener toe voor wanneer de muis de sectie verlaat
        cursorEffectSection.addEventListener('mouseleave', () => {
            // Selecteer het element met de id 'you'
            const youElement = document.getElementById('you');
            // Verander de opacity van het 'you'-element naar 0 wanneer de muis de sectie verlaat
            youElement.style.opacity = 0;
        });
    }); 
```

### Dynamisch maken TeamCursors
Uiteindelijk moest ik de cursors dynamisch maken. Ik vroeg om verduidelijking bij mijn Teamlead, Rowin, over de beste aanpak hiervoor. Hij vertelde me dat ik alle divs en svg's moest verwijderen en er slechts één moest behouden. Daarnaast wilde hij dat wanneer een gebruiker een persoon toevoegt, deze persoon een kleur kan kiezen en dat de svg ook die kleur krijgt, samen met het toevoegen van een naam. 


### Storyblok
Ik heb in Storyblok een aantal dingen gedaan. Ik heb twee nestable blocks aangemaakt en die heb ik **team-cursors** en **svg-items** genoemd. In de block **team-cursors** heb ik enkele field-types toegevoegd; een text genaamd 'title' en een block genaamd 'cursors'. En in de block **svg-items** heb ik de field-types; een text genaamd 'name' en drie keer een plug-in voor de kleuren genaamd 'color', 'gradient_color' en 'box_shadow'. Op deze manier kan er binnen de block **team-cursors** een persoon worden toegevoegd, waar de naam ingevuld kan worden en de kleur gekozen kan worden. Zie de afbeelding hieronder:

![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112861033/1ff97116-053b-4cf2-ad25-3af291529c29)

### Foreach loop voor de cursors
In de onderstaande code wordt eerst gekeken of er cursors zijn om weer te geven. Als dat het geval is, wordt er door elke cursor gelopen met behulp van een for each-loop. Voor elke cursor wordt er een <div> element gemaakt met de class "cursor-item". 

Binnen elke <div> is er een SVG-element dat de kleur krijgt op basis van wat er in Storyblok is ingevuld. De kleur die de SVG krijgt, is de 'color' die we hebben ingesteld in Storyblok

Daarnaast wordt er een <span> element gemaakt met de 'name' van de cursor. De achtergrondkleur van de span wordt ingesteld als een lineaire gradiënt, waarbij gebruik wordt gemaakt van de kleuren 'color' en 'gradient_color'. Ook wordt er een box-shadow toegepast op basis van de meegegeven 'box_shadow'. Zie de code hieronder:
 
```svelte
{#if blok.cursors[0]}
        {#each blok.cursors as svgItems}
            <div class="cursor-item">
                <svg width="25" height="32" viewBox="0 0 25 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M4.90529 31.2229L0 3.52652L23.651 20.0799L11.5249 22.2079L11.2091 22.4418L4.90529 31.2229Z" fill="white"/>
                    <path d="M2.46484 7.37704L5.89854 26.7645L10.2064 20.8325L10.3489 20.629L19.1837 19.0785L2.46484 7.37704Z" fill="{svgItems.color.color}"/>
                </svg>
                <span style="
                    background-image: linear-gradient(to right, {svgItems.color.color}, {svgItems.color.color}, {svgItems.gradient_color.color});
                    box-shadow: 0 0 40px 30px {svgItems.box_shadow.color};">
                    {svgItems.name}
                </span>
            </div>
        {/each} 
    {/if}    
```

## Daan 4.1.2
### Responsive design
Tijdens de accessdash ben ik bezig geweest om een responsive design bijvoorbeeld toe te passen op een paar blokken van de accessdash. Bij accessdash hoeft niet alles volledig responsive te zijn tot mobiel, maar deze blokken zijn dat hier dan nog wel.
```css
  .websites {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(23em, 1fr));
        gap: 1.5em;
        list-style-type: none;
        margin: 0 1em 1em;
        margin-left: 15rem;
    }
```

### Semantische HTML
Semantische HTML is erg belangrijk voor dingen zoals toegankelijkheid, dit is ook erg belangrijk zodat je gemakkelijk je code terug zou kunnen lezen. Daarom ben ik bezig geweest om mijn HTML zo semantisch mogelijk te maken. Zie een voorbeeld hieronder:
```HTML
<section class="heading-container wrapper-large" use:storyblokEditable={blok}>
    <h2>{blok.title}</h2>
</section>

<section class="content-container wrapper-large">
    {#each blok.projects as listItem}
        <article class="left-container">
            <section class="image-container">
                <img src={listItem.image.filename} alt={listItem.image.alt}>
            </section>
            <section class="text-container">
                <h4>{listItem.subtitle}</h4>
                <h3>{listItem.title}</h3>
                <p>{listItem.text}</p>
                <a href={listItem.button_link.cached_url} class="button button-quaternary">
                    <span>{listItem.button_text}</span>
                    <svg viewBox="0 0 22 22" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path d="M4.58203 11H17.4154" stroke="black" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                        <path d="M11 4.5835L17.4167 11.0002L11 17.4168" stroke="black" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                </a>
            </section>
        </article>
    {/each}

    {#if blok.button_text}
        <section class="button-container">
            <a href={blok.button_link.cached_url} class="button button-primary">
                <span>{blok.button_text}</span>
                <svg viewBox="0 0 22 22" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M4.58203 11H17.4154" stroke="black" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M11 4.5835L17.4167 11.0002L11 17.4168" stroke="black" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
            </a>
        </section>
    {/if}
</section>
```

### SCSS
Toen wij wouden gaan beginnen met het coderen van de nieuwe website zijn wij bij elkaar gekomen om te kijken hoe wij van plan waren dit aantepakken. Hier hebben wij het dan gehad over hoe wij onze semantische HTML gingen schrijven, dat wij van plan waren om een Global CSS te gebruiken voor herhalenden punten. Wat vooral uit dit gesprek kwam is dat wij van plan waren om SCSS te gaan gebruiken, SCSS is een verbeterde versie van CSS die je helpt om gemakkelijker en efficiënter stijlen voor websites te schrijven. Scss kan er ook voor zorgen dat je minder classes hoeft te gebruiken. Hieronder staat een voorbeeld van wat SCSS die ik heb gemaakt:
```scss
.heading-container {
    display: flex;
    justify-content: center;
    align-items: center;
    margin-top: 7.5em;

    h2 {
        font-size: 2.5em;
        margin-bottom: 0.5rem;
    }
}

.content-container {
    // max-width: 1200px;
    margin: 3em auto 3em; 
    padding: 1em;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: left;
    color: var(--color-white);
    gap: 6.25em;

    .button-container {
        display: flex;
        justify-content: center;
        align-items: center;
        margin-top: -2.5em;
    }
}

article {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: row;

    h4 {
        margin-bottom: .25em;
        font-weight: 300;
        font-size: 1em;
        font-family: var(--font-degular);
        color: var(--color-white-45);
    }

    h3 {
        font-size: 1.8em;
        margin-bottom: .6em;
    }

    p {
        margin-bottom: 1em;
        font-size: 1em;
        color: var(--color-white-45);
    }

}

// .left-container {
article {
    display: flex;
    flex-direction: row;

    .image-container {
        display: flex;
        align-items: center;
        justify-content: flex-start; 

        img {
            border-radius: 1em;
            max-width: 22.5em;
        }
    }

    .text-container {
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: flex-start; 
        padding: 0 0.5em;
    }
}

// .right-container {
article:nth-of-type(even) {
    display: flex;
    flex-direction: row-reverse; 
    // margin-top: 5em; 

    h4 {
        align-self: flex-start;
    }

    button {
        align-self: flex-start;
    }

    .image-container {
        display: flex;
        align-items: center;
        justify-content: flex-end; 
    }

    .text-container {
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: flex-start; 
        padding: 0 0.5em;
    }
}

article:nth-of-type(odd) {
    flex-direction: row; 
}

article:nth-of-type(even) {
    flex-direction: row-reverse; 
    
    .image-container {
        display: flex;
        align-items: flex-end;
        justify-content: flex-end;
    }
}

.image-container, .text-container {
    flex: .75;
}

.image-container {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0 1em;
    max-width: 30em;
}

.text-container {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 0 1em;
}

@media (max-width: 900px) {
    .content-container {
        align-items: center;
        text-align: left;

        .button-container {
            margin-top: 2em;
        }
    }

    article {
        flex-direction: column;
        // max-width: 600px;
    }

    .image-container img, .text-container {
        width: 100%;
    }


    .heading-container {

        h2 {
            font-size: 2.25em;
        }
    }

    .content-container {
        margin: 0;
    }

    h4 {
        margin-top: 1em;
    }
}
```

### Hi-fi designs Accessdash
Tijdens deze sprint heb ik ook de hi-fi designs van accessdash af kunnen ronden. Ik ben hier een hele tijd mee bezig geweest omdat wij druk bezig waren verschillende versies te maken en bekijken. Hier ben ik bezig geweest om meerdere principes aan te houden, zoals dat voor toegankelijkheid de tekst altijd groter moet zijn dan 15 pixels en heb ik rekening gehouden met kleur contrast.
### Designs accessdash
Hieronder staat de belangrijkste pagina, op deze pagina staan alle links van een partner en kan je snel zien op welk nieveau deze zijn en of ze een goed score hebben.
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/0c03beae-e417-40e4-8eb0-5e71f85ea790)

Hieronder staat het design van de checklist zelf, met deze checklist zou je de WCAG langs moeten kunnen gaan om te kijken of je website goed toegankelijk is.
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/714a6493-7a84-4dd4-8611-08831807426b)
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/3a60dd0d-936a-410c-8469-93072c59052a)

Hieronder staat het design van de admin pagina, hierop kan je zien hoe goed alle partners het doen en kan je zien welke partners je hebt.
![image](https://github.com/Amberhva/Bewijslast-FRD-Sprint20-Amber-Daan/assets/112856372/11969ef2-3362-4faa-bf77-32d0ab89a4ce)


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
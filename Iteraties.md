# Iteratie 1 (3 - 7 juni)
**Website live link:** [infinite-canvas](https://proof-of-concept-cqs9.onrender.com)

* **Opdracht:** het maken van een infinite canvas met afbeeldingen van het Qatar museum. 
* **Core functionaliteit:** Afbeeldingen zien + website in Engels/Arabisch

## Commits
* Eerste commit: [Node opzetten ](https://github.com/fdnd-task/proof-of-concept/commit/bdf25e02dff157af86c7d0ee0983bcfdd168a2e5)
* laatste commit: [footer v5 (responsive)](https://github.com/fdnd-task/proof-of-concept/commit/fb2ad71ca9443090b1a4bfa895ad191336efb897) 

## **Samenvatting Iteratie 1**: <br>
In deze iteratie is onderzoek gedaan naar:
* Wat de opdracht is en welke regels hier aan verbonden zijn
* Wat de de core functionaliteit van deze website is
* Hoe de website eruit ziet in de functional/reliable laag (HTML first, daarna CSS, zonder JS) uit PE piramide
* Eerste browser testen


***

## Briefing/Debriefing (maandag 3 juni)
<details>
<summary> Briefing/Debriefing, wat is de opdracht en wat zijn de regels </summary>
<br>
Ben ingedeeld in het groepje die voor het strategisch ontwerp bureau, Fabrique een opdracht moet maken. Deze opdracht luid: het maken van een infinite canvas.

## Voorbereiding briefing
We hebben een template gemaakt voor onze vragen over de briefing in een google forms document gezet, zodat iedereen van het groepje erbij kunt komen. Deze is ook tijdens/aan het eind van de briefing ingevuld.

[Briefing voorbereiding.pdf](https://github.com/user-attachments/files/15538854/Briefing.voorbereiding.pdf)

<details>
<summary>  Zie Briefing voorbereiding.pdf preview

  </summary>
<br>

![Briefing voorbereiding_Pagina_1](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/a84b8ec5-9f53-4f18-8283-75039fb04bfc)
![Briefing voorbereiding_Pagina_2](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/e2acceaf-f10f-411f-ab6b-aa42c845a76a)
![Briefing voorbereiding_Pagina_3](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/b936c904-d04d-459f-be80-95e9d3a4df8f)
</details>

## Briefing
Wanneer we bij het Amsterdamse kantoor van de fabrique waren aangekomen werden we door Judith (fullstacker) en Felix (UX designer) verwelkomt. <br>

### Presentatie
In de briefing presentatie hebben ze uitgelegd hoe hun bedrijf in elkaar zit en wat de opdracht inhoud.
We hebben de opdracht gedeelte van deze presentatie in slack (professionele discord) opgestuurd gekregen na deze briefing:

[opdracht-fabrique.pdf](https://github.com/user-attachments/files/15539057/opdracht-fabrique.pdf)

<details>
<summary>  Zie opdracht-fabrique.pdf preview </summary>
<br>

![opdracht-fabrique_Pagina_1](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/4dc7ba8e-fcf8-4414-86f5-95f4a3756ded)
![opdracht-fabrique_Pagina_2](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/a9625bac-eed0-4d55-b9b0-f41d798de715)
![opdracht-fabrique_Pagina_3](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/c850a40b-b168-4fe0-9bbe-2c617c68027e)
![opdracht-fabrique_Pagina_4](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/6830063d-d67b-4196-b85e-7cabfeab2ccb)
![opdracht-fabrique_Pagina_5](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/09cf0f61-8e54-4a7e-b716-cab84f54f295)
![opdracht-fabrique_Pagina_6](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/da98809d-74b7-4ff4-b117-b249ecd1c0c9)
![opdracht-fabrique_Pagina_7](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/8a2362f6-3da4-4bb2-94a9-76cd6569c8e2)
![opdracht-fabrique_Pagina_8](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/298e82c2-3966-44b2-a587-9f43c43878f4)

</details>

#### Belangrijke punten:
**Requirements:**
* API driven
* Responsive
* SEO friendly
* Accessible (WCAG AA)
* Multilingual (LTR & RTL)
* Performant

**Infinite canvas:**
* Randomized objects on load
* Zoomable (200% in, 50% out)
* Pannable (hence infinite)
* Filterable (on hover)

**Good to mention:**
* Infinite canvas logic, think it through
* Fonts are ffa (use any Latin and Arabic font)
* Navigation can be hardcoded (EN / AR)
* Hamburger (menu overlay) can be dismissed
* Search is just a field, no endpoint

**Bonus points:**
* new/random images
* sweet performance on tablets/phones
* Hamburger menu actually working to create an overlay menu on desktop & mobile

### Aantekeningen
Tijdens deze briefing heb ik aantekeningen gemaakt in mijn notitie boekje.

<details>
<summary>  Zie notitieboekje preview </summary>
<br>

![WhatsApp Image 2024-06-03 at 22 08 39](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/8ed77c98-0dc9-4223-9680-74a6588d6eee)
![WhatsApp Image 2024-06-03 at 22 08 39 (1)](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/9e50ffdf-4c5f-40a0-8262-8095896679a1)

</details>

## Debriefing
Na aanleiding van de briefing is er een debriefing gemaakt met onze groep.

[Fabrique-debriefing-FDND.pdf](https://github.com/user-attachments/files/15539317/Fabrique.Amsterdam.pdf)

<details>
<summary>  Zie Fabrique-debriefing-FDND.pdf preview </summary>
<br>

![Fabrique Amsterdam_Pagina_1](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/ced18112-002a-4e60-a75a-bf7f662e71c8)
![Fabrique Amsterdam_Pagina_2](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/abf4f531-0066-47d9-a536-23d996082349)

</details>

### Antwoord
In slack is door Judith/Felix het volgende beantwoord:

</details>

## Communicatie middelen (maandag 3 juni)
<details>
<summary> Welke communicatie middelen er worden intern (medestudenten) en extern (opdrachtgever)</summary>
<br>

### Binnen de groep
- Discord: We gaan voornamelijk contact op nemen via discord.
- Fysiek: Wanneer we fysiek op school zijn kunnen we elkaar te hulp schieten.
- Teams: Dit contact houden we als we vragen hebben met de docenten.
- Google Drive: Dit hebben we opgezet voor bv de briefing/debriefing en eventueel nog andere documenten.

### Met de opdrachtgever:
- Slack: We houden contact met de opdrachtgevers via slack.
- Donderdagen: We hebben elke week een feedback ronde op donderdagen voor hulp/vragen/vorderingen.

</details>

## Onderzoek voor infinite canvas: (maandag 3 juni)
<details>
<summary> Onderzoek over een pannable/zoomable website </summary>
<br>

### code stuff:
- [Stackoverflow uitleg](https://stackoverflow.com/questions/64835486/how-to-make-an-infinite-html5-canvas-which-can-be-zoomed-and-panned)
- [HTML 5 whiteboard canvas (Tom Humphries)](https://medium.com/@tom.humph/creating-an-infinite-whiteboard-97527e886712)
- [Infinite canvas code + uitleg](https://github.com/Azeirah/infinite-canvas)
- [Infinite canvas zoom + pan uitleg](https://www.sandromaglione.com/articles/infinite-canvas-html-with-zoom-and-pan)
- [Notebox code (met typescript)](https://codesandbox.io/p/sandbox/infinite-canvas-react-nhfbb0?file=%2Fsrc%2Fmodules%2Fstate%2FCanvasStore.ts)
- [Canvas pan + zoom](https://harrisonmilbradt.com/articles/canvas-panning-and-zooming)

<br>

- [Youtube canvas tutorial playlist](https://youtube.com/playlist?list=PLSxgVLtIB0IFmQGuVMSE_wDHPW5rq4Ik7&si=-AbKtvW0wLJflg8B)
- [Youtube canvas tutorial 2](https://www.youtube.com/watch?v=3GqUM4mEYKA)

### Voorbeelden:
- [Google best things](https://shopping.google.com/m/bestthings/)
- [GSAP? met foto's](https://gsap.com/community/forums/topic/23529-infinite-canvas-effect-with-gsap/)


Bevindingen/denkproces:
- je moet de offset x en offset y waarnemen?
- Bij inzoomen moet je de offset x en offset y veranderen (content moet opnieuw gelezen worden?)?
- HTML5 word er gebruikt om een `<canvas>` te maken (werkt niet meer als javascript het niet meer doet) 
Ik kan hierbij de html tag `<noscript>` gebruiken en hierbij de images te genereren waarbij je probs verticaal kan scrollen. Waarschijnlijk kan je het met css dat ook infinite maken.

</details>

## Node opzetten (maandag 3 juni)
Na de de opdracht hebben geanalyseerd is de node code opgezet: [commit](https://github.com/fdnd-task/proof-of-concept/commit/bdf25e02dff157af86c7d0ee0983bcfdd168a2e5)

## Eerste schetsen (dinsdag 4 juni)

<details>
<summary> Eerste schets fase van het infinite canvas met hulp van mijn bevindingen + hulp van docenten  </summary>
<br>

## Opdracht Wireflow naar ServerSide
1. Vraag opdrachtgever: Een infinite canvas maken die kan zoomen + pan.
2. Core functionaliteit: Afbeeldingen van heet museum laten zien.
3. Verschillende schets technieken om grip te krijgen op de opdracht:

## Eerste schets
Had schetsen gemaakt en daarna met Joost en Sanne over deze opdracht gepraat. Joost zei dat ik gebruik moet maken van animation scrolling.

<details open>
<summary></summary>

![WhatsApp Image 2024-06-05 at 11 14 33](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/69ab4e48-a223-4c7d-8918-93749481e29a)

</details>

Het gebruik maken van canvas word afgeraden (kan ook niet zonder JS niet PE of accessibel).

## Sanne schetsen
<details open>
<summary></summary>

![WhatsApp Image 2024-06-05 at 11 14 34 (1)](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/88766002-efaf-45a4-bab8-68e80c8bd292)
![WhatsApp Image 2024-06-05 at 11 14 34 (2)](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/8f797025-fccc-464e-ad05-f25f7335d413)
![WhatsApp Image 2024-06-05 at 11 14 34 (3)](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/e8400235-b0c9-4857-8ebe-7bd116f144e9)
![WhatsApp Image 2024-06-05 at 11 14 35](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/747bd079-1032-4774-89ad-52da816c4c8e)

Sanne heeft opties aan me gegeven om dit PE te kunnen maken. Het idee is om op `onscroll`/`click` event `li` elementen random te clonen met javascript. Ook heeft hij uitgelegd dat `columns` een ding is in CSS om zo wanneer JS niet aanwezig is de afbeeldingen met columns displayen.

</details>

## Eind schetsen week 1
<details open>
<summary></summary>

![WhatsApp Image 2024-06-05 at 11 14 34](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/029782f2-7f2b-4c8d-801a-1aa207cdc621)
> Schetsen zonder en met JS

![WhatsApp Image 2024-06-05 at 11 14 35 (1)](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/ddd4c3e3-19bc-47a0-b982-4bdaf8f6c194)
> Wat ik nodig heb voor het javascript gedeelte

</details>

Ik ga wanneer er geen Javascript aanwezig is word de afbeeldingen met css `column` gedisplayed.

Wanneer Javascript aanwezig is het idee om random elementen te clonen die al in de viewport aanwezig is. 

<br>

Heb dit met een [codepen](https://github.com/Anna-Kyra/proof-of-concept/wiki/3.-Bouwen#codepen) getest zie bouwen.

</details>

## Experiment clonen codepen (dinsdag 4 juni)
<details>
<summary> Heb in een codepen geëxperimenteerd met het clonen van elementen in JS </summary>

## Handige linkjes
- [getBoundingClientRect() ](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)
> returns value top, height, width, etc.

## Codepen
https://codepen.io/the_legends_of_panda/pen/eYaWMYv?editors=1011

Heb in codepen het clonen die ik in mijn [schetsen](https://github.com/Anna-Kyra/proof-of-concept/wiki/2.-Ontwerpen#eind-schetsen-week-1) heb getest.

</details>



## Opzet PE zonder JS (woensdag 5 juni)

<details>
<summary> Hier is de opzet van de website zonder JS te gebruiken (functional/reliable laag van de PE piramide) </summary>

Heb een opzet gemaakt met hoe de site eruit ziet zonder JS. Het idee is om de img te laten zien met een horizontale scroll, omdat de afbeeldingen laten zien het belangrijkste is voor de gebruiker.

- [Content zonder JS](https://github.com/fdnd-task/proof-of-concept/commit/2f1974d24668454fdc49c15e5527b8ae601c2a81) (alleen de img)
- [Header v1](https://github.com/fdnd-task/proof-of-concept/commit/2c6dadd22f5d31e81333bb5c4a13bcb0dd2e56ef)
- [Footer v1](https://github.com/fdnd-task/proof-of-concept/commit/f87aa6eb0e7a5944126ab2b514fcfe9b7619eb00)

<details>
<summary> Preview zonder JS </summary>

<img width="1680" alt="Scherm­afbeelding 2024-06-06 om 11 09 45" src="https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/3c53ce47-08d5-4c6d-a028-0c81d7ed93b6">

</details>

</details>



## Engels naar Arabisch (donderdag 6 juni)
<details>
<summary> Highlighting code van Engelse naar Arabische pagina </summary>


<details>
<summary> Preview engelse pagina </summary>

<img width="1793" alt="Naamloos_Pagina_1" src="https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/cc66f801-43ad-4aa7-9614-23898a74edf8">


</details>

<details>
<summary> Preview arabische pagina </summary>

<img width="1793" alt="Naamloos_Pagina_2" src="https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/4106980d-0841-4f94-893e-ad78c17cb906">


</details>

### Menu
In het menu is er een knop aanwezig om de website te troggelen van het Engels naar het Arabisch. Hierbij moest nagedacht worden naar de lees richting van de website (Engels 'left to right' - Arabisch 'right to left').
In deze code staan er ook al tekst die al in het arabisch is geschreven hierbij is de `lang="ar"`in het element zelf geschreven. Plus de direction `dir="rtl` is hierbij geschreven om te laten zien dat de tekst rechts lijnend moet zijn.
> hierbij de code van het hele menu [permalink](https://github.com/Anna-Kyra/proof-of-concept/blob/fb2ad71ca9443090b1a4bfa895ad191336efb897/views/partials/nav.ejs#L1-L76). Deze nav pagina is in als een partial opgemaakt.

#### Engels naar Arabisch knop:
**Node Get routes**
In de server JS is van het zelfde index document andere routes gemaakt om van taal te veranderen. In de .ejs files worden if statements gebruikt om de taal te veranderen.
```JS
// ROUTES
app.get('/', function (request, response) {  
    response.render('index', {
        current: '/en', //om te laten zien dat dit de engelse pagina is
        images: imagesData.data
    })
})

app.get('/ar', function (request, response) {  
    response.render('index', {
        current: '/ar', //om te laten zien dat dit de arabische pagina is
        images: imagesData.data        
    })
})
```

**HTML**
In de html is voor de knop om de taal te veranderen deze knop gemaakt. Van de get route is alleen de `current` anders en zou wordt de taal en de link veranderd. De `lang` tag word hier gebruikt, omdat dit in een andere taal is dan de rest van de pagina (in de html `lang`).
```HTML
        <li class="mobile-hidden">
            <% if (current == '/en') { %> 
                <a href="/ar"  lang="ar" dir="rtl">العربية</a> 
            <% } %> 
            <% if (current == '/ar') { %> 
                <a href="/" lang="en" dir="ltr">English</a>  
            <% } %>

        </li>
```

### engels en arabische code
**Wel lang in code**
In deze code worden de twee talen boven elkaar laten zien ondanks de taal van de pagina, daarom is de 'lang' tag hier belangrijk
```HTML
        <li class="tablet-hidden">
            <a href="">
                <p lang="ar" dir="rtl">زيـــارة</p> 
                <p lang="en" dir="ltr">Visit</p> 
            </a>
        </li>
```

**Geen lang in code**
In deze code is de taal hetzelfde als de rest van de pagina. Daarom is het niet nodig om de `lang` in het element te plaatsen, omdat dit al word gedaan in de `html` tag in de head.
```HTML
        <li>
            <a href="" class="icon">
                <svg height="30" shape-rendering="crispEdges" viewBox="0 0 30 30" width="30" xmlns="http://www.w3.org/2000/svg"><path d="M7 11.5h16v2H7z"></path><path d="M7 17.5h16v2H7z"></path></svg>
                <% if (current == '/en') { %> 
                    menu
                <% } %> 
                <% if (current == '/ar') { %> 
                    قائمة
                <% } %>   
            </a>
        </li>
```

### CSS styling
In de CSS word de `tekst-align` en `direction` veranderd voor de twee talen. Met de pseudo element `*:lang()` word de taal genoemd van alle elementen. (de `color` was voor het testen. Dit gaat weg bij het refactoren).
> The :lang() CSS pseudo-class matches elements based on the language they are determined to be in. - [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/:lang)
```CSS
*:lang(ar) {
    text-align: right;
    /* color: red; */
    direction: rtl;
    -webkit-locale: "ar";
}

*:lang(en) {
    text-align: left;
    /* color: blue; */
    direction: ltr;
    -webkit-locale: "en";
}
```

## Safari bug (CSS nesting)
Blijkbaar ondersteund Safari CSS nesting nog niet zo goed, lokaal laat de 'can I use' weten dat de laatste versies van Safari dit wel ondersteund. Na veel geprobeerd te hebben kwam ik hier achter. De CSS nesting op de pseudo elementen werken tevens wel.

> [Safari bug fix commit](https://github.com/fdnd-task/proof-of-concept/commit/8fe02f57ae27d8c776f735ee1ed31a383fc65a6f)

#### Code voor fix
```CSS
header nav {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    background-color: white;
    align-items: center;
    z-index: 5;
    width: 100%;
    padding: 5px 2em 5px 5px;

    text-transform: uppercase;
    font-weight: bold;
    height: 70px;

    svg {
        height: 100%;
        width: auto;
    }  

    a {
        all: unset;
        cursor: pointer;
        line-height: 1.25em;
        display: inline-block;
        text-align: justify;

        p {
            width: 100%;
            text-align: left;
            text-align: justify;

            &:lang(ar) {
                unicode-bidi: isolate;
                text-align: justify;

            }

        }


        &:hover {
            text-decoration: underline;
        }

    }
    .icon {
        display: flex;
        justify-content: center;
        align-items: center;
    }
    height: 70px;         
}
```

#### Code na fix
```CSS
header nav {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    background-color: white;
    align-items: center;
    border-bottom: 0.1rem solid black;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 100;
    width: 100%;
    padding: 5px 2em 5px 5px;
    text-transform: uppercase;
    font-weight: bold;
    height: 70px; 
    
    &:lang(ar) {
        padding: 5px 5px 5px 2em;
    }
}

header ul {
    display: -webkit-flex;
    display: flex ;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    list-style: none;
    gap: 1em;
}

//etc.
```

</details>


## Eerste browser test (woensdag 5 Juni)

<details> 
<summary> Ik heb de websites getest eerst in Chrome en daarna in Firefox en Safari. </summary>

### Chrome
Chrome is de browser waar deze pagina word gemaakt. Dus dit is de voorbeeld website voor alle andere browsers.
<img width="1793" alt="Naamloos_Pagina_1" src="https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/a55a134c-6c81-4393-b8bc-73e52ee58e4e">

### Firefox
Werkt perfect, net als in chrome
![Scherm­afbeelding 2024-06-09 om 16 30 54](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/d3801b90-1dac-46ed-bac6-80fe4e4cc135)

### Safari 1
Het blijkt na het testen dat safari veel css styling niet pakt.
![Scherm­afbeelding 2024-06-06 om 11 16 05](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/964c3920-e83d-4e8a-8604-d764734ff275)

### Safari 2
Blijkbaar ondersteund Safari CSS nesting nog niet zo goed, lokaal laat de 'can I use' weten dat de laatste versies van Safari dit wel ondersteund. Na veel geprobeerd te hebben kwam ik hier achter. De CSS nesting op de pseudo elementen werken tevens wel.
![Scherm­afbeelding 2024-06-09 om 16 39 03](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/50805f7a-572c-4d30-911a-7feb7d29c02f)

> [Safari bug fix commit](https://github.com/fdnd-task/proof-of-concept/commit/8fe02f57ae27d8c776f735ee1ed31a383fc65a6f)

#### Code voor fix
```CSS
header nav {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    background-color: white;
    align-items: center;
    z-index: 5;
    width: 100%;
    padding: 5px 2em 5px 5px;

    text-transform: uppercase;
    font-weight: bold;
    height: 70px;

    svg {
        height: 100%;
        width: auto;
    }  

    a {
        all: unset;
        cursor: pointer;
        line-height: 1.25em;
        display: inline-block;
        text-align: justify;

        p {
            width: 100%;
            text-align: left;
            text-align: justify;

            &:lang(ar) {
                unicode-bidi: isolate;
                text-align: justify;

            }

        }


        &:hover {
            text-decoration: underline;
        }

    }
    .icon {
        display: flex;
        justify-content: center;
        align-items: center;
    }
    height: 70px;         
}
```

#### Code na fix
```CSS
header nav {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    background-color: white;
    align-items: center;
    border-bottom: 0.1rem solid black;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 100;
    width: 100%;
    padding: 5px 2em 5px 5px;
    text-transform: uppercase;
    font-weight: bold;
    height: 70px; 
    
    &:lang(ar) {
        padding: 5px 5px 5px 2em;
    }
}

header ul {
    display: -webkit-flex;
    display: flex ;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    list-style: none;
    gap: 1em;
}

//etc.
```

</details>


## Code review iteratie 1 (vrijdag 7 juni)
<details> 
<summary> Code review over de eerste iteratie code </summary>

* Issue van code review eerste iteratie: [issue #1](https://github.com/Anna-Kyra/proof-of-concept/issues/1)

Bij deze code review heb ik de opdracht uitgelegd en heb ik het volgende gevraagd:
* Kijken of de ejs if statements goed zijn met engels en arabisch
* Ideeën hoe ik de afbeeldingen oneindig kan laten scrollen
* CSS/HTML validation

Antwoord van Rukiya:
* je if statement werkt nu goed dat is mooi
* Geen idee hoe je dat moet doen maar volgens mij heeft Koop al een aantal tips gegeven.
* Je css code ziet er netjes uit, je zou iets meer comments kunnen zetten voor mensen die je code nog nooit hebben gezien.
* Succes met je project, het ziet er al goed uit

</details>


***


***

# Iteratie 2 (7 / ... juni)
**Website live link:** [infinite-canvas](https://proof-of-concept-cqs9.onrender.com)
* Het maken van een meerdere pagina knop zonder JS.

## Commits
* Eerste commit: 
* laatste commit: 

## **Samenvatting Iteratie 2**: <br>


***


## Tweede schets fase (vrijdag 7 juni)

<details>
<summary> Had feedback gekregen om paginering te gebruiken van koop. + met @starting in css start je in het midden van de pagina feedback van Sanne. Daar gaan deze schetsen over. </summary>

<br>

Feedback gekregen van koop om paginering te gebruiken om de afbeeldingen in te laden.

<details open>
<summary> Schetsen over paginering </summary>

## Schetsen Koop uitleg
![20240607_115419](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/ed59c33c-99f8-4203-86c2-934541fd33a9)

## Schetsen na uitleg
![WhatsApp Image 2024-06-08 at 16 05 14](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/6d5da8ff-3abe-471e-a95a-0526354ccafe)

</details>

## Ander idee van Sanne
Sanne had op CSS aan iemand gevraagd hoe ver je kan komen met infinite scrolling en blijkbaar kan je met chromium browsers met `@starting` in het midden beginnen van de pagina.

> [codepen voorbeeld Sanne](https://codepen.io/shooft/pen/gOJWoQG)

#### highlighted code uit codepen

```CSS
// een foto
// de foto's snappen binnen de scroll-container
li {
	--aspect-ratio:1;
	
	margin-bottom:1em;
	aspect-ratio:var(--aspect-ratio);
	overflow:hidden;
	
	// alle li's snappen in het midden van de ul
	scroll-snap-align:center;
	
	background-size:cover;
	background-position:center;
}

// maar alle li's behalve de li met de class hier-starten
// sanppen wel pas na .5s
li:not(.hier-starten) {
	// om te beginnen snappen de li's niet
	@starting-style {
		scroll-snap-align:none;
	}
	
	// na de transitie is de starting-style niet meer van toepassing
	transition-property:scroll-snap-align;
	transition-delay:.5s;

	// om te zorgen dat scroll-snap-align kan animeren van none naar center;
	transition-behavior: allow-discrete;
	
	// en als @starting-style niet werkt
	// dan start je gewoon links boven
}


// om hier-starten een beetje te highlighten 
li.hier-starten {
	dislay:grid;
	place-content:center;
	place-items:center;
	
	border-radius:2em;
}

li.hier-starten div {
	background-color:yellow;
	
	padding:.5em 1em;
	
	text-align:center;
	font-weight:bold;
}
```

### Schetsen na feedback Sanne
![WhatsApp Image 2024-06-10 at 11 23 40](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/cadffe3d-fb6d-4baf-9ebc-8380b18685e4)
</details>

## ✨Feedback Cyd✨(maandag 10 juni)
<details>
<summary> Feedback van ✨Cyd✨ voor het infinite scrollen </summary>
<br>

Code over het infinite scrollen Cyd: https://gist.github.com/Sidstumple/9fa084f5237f139791d8c67053a1941c 

<details>
<summary> Preview code infinite scrollen van ✨Cyd✨ </summary>
<br>

```JS
import gsap from 'gsap'
import NormalizeWheel from 'normalize-wheel'
import { lazyLoad } from '../base/lazy-load'

let boundings = []
 
const scrollContainer = document.querySelector('.cards')
if (scrollContainer) {
  new InfiniteScroll({ container: scrollContainer })
}

class InfiniteScroll {
  constructor(options) {
    this.container = options.container
    this.htmlCards = this.container.querySelectorAll('.cards > .card') // one item

    this.cards = []
    this.shapes = []
    this.stopScroll = false
    this.activeOverlay = null
    this.activeCard = null
    this.activeMedias = null
    this.activeShapes = null
    this.activeText = null
    this.hasLoaded = false
    this.openCardTimeline = gsap.timeline()
    this.closeCardTimeline = gsap.timeline()
    this.closing = false
    this.scroll = {
      ease: 0.05,
      currentX: 0,
      currentY: 0,
      targetX: 0,
      targetY: 0,
      lastX: 0,
      lastY: 0
    }
    this.isDragging = false
    this.speedY = 0.5
    this.speedX = 0.1
    this.titleX = 0

    this.onResize()
    this.addEventListeners()
    this.update()
  }
  /**
   * Events.
  */
  onTouchDown(event) {
    if (!this.overlayOpen) {
      this.isDown = true

      this.scroll.positionX = this.scroll.currentX
      this.scroll.positionY = this.scroll.currentY
      this.startX = event.touches ? event.touches[0].clientX : event.clientX
      this.startY = event.touches ? event.touches[0].clientY : event.clientY
    }
  }

  onTouchMove(event) {
    if (!this.isDown) return
    if (!this.overlayOpen) {
      this.isDragging = true
      const x = event.touches ? event.touches[0].clientX : event.clientX
      const y = event.touches ? event.touches[0].clientY : event.clientY
      const distanceX = (this.startX - x) * 2
      const distanceY = (this.startY - y) * 2

      this.scroll.targetX = this.scroll.positionX + distanceX
      this.scroll.targetY = this.scroll.positionY + distanceY
    }
  }

  onTouchUp() {
    if (!this.overlayOpen) {
      this.isDown = false
      this.isDragging = false
    }
  }

  onWheel(event) {
    if (!this.overlayOpen) {
      const normalized = NormalizeWheel(event)
      const speedX = normalized.pixelX
      const speedY = normalized.pixelY

      this.scroll.targetX += speedX * 0.5
      this.scroll.targetY += speedY * 0.5
    }
  }

  /**
   * Resize.
  */
  onResize() {
    this.screen = {
      width: window.innerWidth,
      height: window.innerHeight,
    }
    this.containerHeight = this.container.offsetHeight
    this.containerWidth = this.container.offsetWidth
    this.cards = []
    this.resetItems()
    
    this.htmlCards.forEach((card, i) => {
      const bounds = card.getBoundingClientRect()
      this.cards.push({
        bounds,
        card,
        extraX: 0,
        extraY: 0,
      })
    })
  }
  /**
   * Update.
  */
  update() {
   if (!this.stopScroll) {
        this.scroll.targetY += this.speedY
        this.scroll.targetX += this.speedX
      }
      if (this.isDragging) {
        this.container.classList.add('is-dragging')
      } else {
        this.container.classList.remove('is-dragging')
      }
      this.scroll.currentY = lerp(this.scroll.currentY, this.scroll.targetY, this.scroll.ease)
      this.scroll.currentX = lerp(this.scroll.currentX, this.scroll.targetX, this.scroll.ease)

      if (this.scroll.currentY > this.scroll.lastY) {
        this.directionY = 'down'
        this.speedY = 0.5
      } else if (this.scroll.currentY < this.scroll.lastY) {
        this.directionY = 'up'
        this.speedY = -0.5
      } else {
        this.directionY = 'down'
      }
      if (this.scroll.currentX > this.scroll.lastX) {
        this.directionX = 'left'
        this.speedX = 0
      } else if (this.scroll.currentX < this.scroll.lastX) {
        this.directionX = 'right'
        this.speedX = 0
      }
      if (this.cards) {
        this.cards.forEach(card => this.updateCard(card, this.scroll, this.directionX, this.directionY))
      }

      this.scroll.lastY = this.scroll.currentY
      this.scroll.lastX = this.scroll.currentX
    

    window.requestAnimationFrame(this.update.bind(this))
      
  }

  updateCard(item, scroll, dirX, dirY) {
    let y = -scroll.currentY - item.extraY
    let x = -scroll.currentX - item.extraX

    gsap.set(item.card, {
      x,
      y,
    })
    this.isBefore = (item.bounds.y + y) > this.screen.height
    this.isAfter = (item.bounds.y + item.bounds.height) + y < 0
    if (dirY === 'up' && this.isBefore) {
      item.extraY += this.containerHeight

      this.isBefore = false
      this.isAfter = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }

    if (dirY === 'down' && this.isAfter) {
      item.extraY -= this.containerHeight

      this.isBefore = false
      this.isAfter = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }
    this.isRight = (item.bounds.x + x) > this.screen.width

    this.isLeft = (item.bounds.x + item.bounds.width) + x < 0
    if (dirX === 'left' && this.isLeft) {
      item.extraX -= this.containerWidth

      this.isLeft = false
      this.isRight = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }
    if (dirX === 'right' && this.isRight) {
      item.extraX += this.containerWidth

      this.isLeft = false
      this.isRight = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }

  }
  resetItems() {
    this.scroll = {
      ease: 0.05,
      currentX: 0,
      currentY: 0,
      targetX: 0,
      targetY: 0,
      lastX: 0,
      lastY: 0
    }

    this.speedY = 0.5
    this.speedX = 0.1
    this.titleX = 0
    gsap.set(this.htmlCards, {
      y: 0, x: 0
    })
    gsap.set(this.htmlShapes, {
      y: 0, x: 0
    })
  }

  /**
   * Listeners.
   */
  addEventListeners() {
    window.addEventListener('resize', this.onResize.bind(this))

    window.addEventListener('mousewheel', this.onWheel.bind(this), { passive: true })
    window.addEventListener('wheel', this.onWheel.bind(this), { passive: true })

    window.addEventListener('mousedown', this.onTouchDown.bind(this), { passive: true })
    window.addEventListener('mousemove', this.onTouchMove.bind(this), { passive: true })
    window.addEventListener('mouseup', this.onTouchUp.bind(this), { passive: true })

    window.addEventListener('touchstart', this.onTouchDown.bind(this), { passive: true })
    window.addEventListener('touchmove', this.onTouchMove.bind(this), { passive: true })
    window.addEventListener('touchend', this.onTouchUp.bind(this), { passive: true })
  }
}

export function lerp(p1, p2, t) {
  return p1 + (p2 - p1) * t
}
```

</details>

Tutorial waarop deze code is gebaseerd: https://codrops.com/Tutorials/InfiniteAutoScrollingGallery/index2.html
Normal-wheel script: 

```HTML
<script src="[https://gist.github.com/akella/11574989a9f3cc9e0ad47e401c12ccaf.js"></script>
```### Schetsen na feedback Sanne
![WhatsApp Image 2024-06-10 at 11 23 40](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/cadffe3d-fb6d-4baf-9ebc-8380b18685e4)

## ✨Feedback Cyd✨
Code over het infinite scrollen Cyd: https://gist.github.com/Sidstumple/9fa084f5237f139791d8c67053a1941c 

<details>
<summary> Preview code infinite scrollen van ✨Cyd✨ </summary>
<br>

```JS
import gsap from 'gsap'
import NormalizeWheel from 'normalize-wheel'
import { lazyLoad } from '../base/lazy-load'

let boundings = []
 
const scrollContainer = document.querySelector('.cards')
if (scrollContainer) {
  new InfiniteScroll({ container: scrollContainer })
}

class InfiniteScroll {
  constructor(options) {
    this.container = options.container
    this.htmlCards = this.container.querySelectorAll('.cards > .card') // one item

    this.cards = []
    this.shapes = []
    this.stopScroll = false
    this.activeOverlay = null
    this.activeCard = null
    this.activeMedias = null
    this.activeShapes = null
    this.activeText = null
    this.hasLoaded = false
    this.openCardTimeline = gsap.timeline()
    this.closeCardTimeline = gsap.timeline()
    this.closing = false
    this.scroll = {
      ease: 0.05,
      currentX: 0,
      currentY: 0,
      targetX: 0,
      targetY: 0,
      lastX: 0,
      lastY: 0
    }
    this.isDragging = false
    this.speedY = 0.5
    this.speedX = 0.1
    this.titleX = 0

    this.onResize()
    this.addEventListeners()
    this.update()
  }
  /**
   * Events.
  */
  onTouchDown(event) {
    if (!this.overlayOpen) {
      this.isDown = true

      this.scroll.positionX = this.scroll.currentX
      this.scroll.positionY = this.scroll.currentY
      this.startX = event.touches ? event.touches[0].clientX : event.clientX
      this.startY = event.touches ? event.touches[0].clientY : event.clientY
    }
  }

  onTouchMove(event) {
    if (!this.isDown) return
    if (!this.overlayOpen) {
      this.isDragging = true
      const x = event.touches ? event.touches[0].clientX : event.clientX
      const y = event.touches ? event.touches[0].clientY : event.clientY
      const distanceX = (this.startX - x) * 2
      const distanceY = (this.startY - y) * 2

      this.scroll.targetX = this.scroll.positionX + distanceX
      this.scroll.targetY = this.scroll.positionY + distanceY
    }
  }

  onTouchUp() {
    if (!this.overlayOpen) {
      this.isDown = false
      this.isDragging = false
    }
  }

  onWheel(event) {
    if (!this.overlayOpen) {
      const normalized = NormalizeWheel(event)
      const speedX = normalized.pixelX
      const speedY = normalized.pixelY

      this.scroll.targetX += speedX * 0.5
      this.scroll.targetY += speedY * 0.5
    }
  }

  /**
   * Resize.
  */
  onResize() {
    this.screen = {
      width: window.innerWidth,
      height: window.innerHeight,
    }
    this.containerHeight = this.container.offsetHeight
    this.containerWidth = this.container.offsetWidth
    this.cards = []
    this.resetItems()
    
    this.htmlCards.forEach((card, i) => {
      const bounds = card.getBoundingClientRect()
      this.cards.push({
        bounds,
        card,
        extraX: 0,
        extraY: 0,
      })
    })
  }
  /**
   * Update.
  */
  update() {
   if (!this.stopScroll) {
        this.scroll.targetY += this.speedY
        this.scroll.targetX += this.speedX
      }
      if (this.isDragging) {
        this.container.classList.add('is-dragging')
      } else {
        this.container.classList.remove('is-dragging')
      }
      this.scroll.currentY = lerp(this.scroll.currentY, this.scroll.targetY, this.scroll.ease)
      this.scroll.currentX = lerp(this.scroll.currentX, this.scroll.targetX, this.scroll.ease)

      if (this.scroll.currentY > this.scroll.lastY) {
        this.directionY = 'down'
        this.speedY = 0.5
      } else if (this.scroll.currentY < this.scroll.lastY) {
        this.directionY = 'up'
        this.speedY = -0.5
      } else {
        this.directionY = 'down'
      }
      if (this.scroll.currentX > this.scroll.lastX) {
        this.directionX = 'left'
        this.speedX = 0
      } else if (this.scroll.currentX < this.scroll.lastX) {
        this.directionX = 'right'
        this.speedX = 0
      }
      if (this.cards) {
        this.cards.forEach(card => this.updateCard(card, this.scroll, this.directionX, this.directionY))
      }

      this.scroll.lastY = this.scroll.currentY
      this.scroll.lastX = this.scroll.currentX
    

    window.requestAnimationFrame(this.update.bind(this))
      
  }

  updateCard(item, scroll, dirX, dirY) {
    let y = -scroll.currentY - item.extraY
    let x = -scroll.currentX - item.extraX

    gsap.set(item.card, {
      x,
      y,
    })
    this.isBefore = (item.bounds.y + y) > this.screen.height
    this.isAfter = (item.bounds.y + item.bounds.height) + y < 0
    if (dirY === 'up' && this.isBefore) {
      item.extraY += this.containerHeight

      this.isBefore = false
      this.isAfter = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }

    if (dirY === 'down' && this.isAfter) {
      item.extraY -= this.containerHeight

      this.isBefore = false
      this.isAfter = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }
    this.isRight = (item.bounds.x + x) > this.screen.width

    this.isLeft = (item.bounds.x + item.bounds.width) + x < 0
    if (dirX === 'left' && this.isLeft) {
      item.extraX -= this.containerWidth

      this.isLeft = false
      this.isRight = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }
    if (dirX === 'right' && this.isRight) {
      item.extraX += this.containerWidth

      this.isLeft = false
      this.isRight = false
      gsap.timeline()
        .set(item.card, {
          '--scale': 0
        })
        .to(item.card, {
          '--scale': 0.7,
          duration: 0.4,
          ease: 'Power4.out'
        })
    }

  }
  resetItems() {
    this.scroll = {
      ease: 0.05,
      currentX: 0,
      currentY: 0,
      targetX: 0,
      targetY: 0,
      lastX: 0,
      lastY: 0
    }

    this.speedY = 0.5
    this.speedX = 0.1
    this.titleX = 0
    gsap.set(this.htmlCards, {
      y: 0, x: 0
    })
    gsap.set(this.htmlShapes, {
      y: 0, x: 0
    })
  }

  /**
   * Listeners.
   */
  addEventListeners() {
    window.addEventListener('resize', this.onResize.bind(this))

    window.addEventListener('mousewheel', this.onWheel.bind(this), { passive: true })
    window.addEventListener('wheel', this.onWheel.bind(this), { passive: true })

    window.addEventListener('mousedown', this.onTouchDown.bind(this), { passive: true })
    window.addEventListener('mousemove', this.onTouchMove.bind(this), { passive: true })
    window.addEventListener('mouseup', this.onTouchUp.bind(this), { passive: true })

    window.addEventListener('touchstart', this.onTouchDown.bind(this), { passive: true })
    window.addEventListener('touchmove', this.onTouchMove.bind(this), { passive: true })
    window.addEventListener('touchend', this.onTouchUp.bind(this), { passive: true })
  }
}

export function lerp(p1, p2, t) {
  return p1 + (p2 - p1) * t
}
```

</details>

Tutorial waarop deze code is gebaseerd: https://codrops.com/Tutorials/InfiniteAutoScrollingGallery/index2.html
Normal-wheel script: 

```HTML
<script src="[https://gist.github.com/akella/11574989a9f3cc9e0ad47e401c12ccaf.js"></script>
```

</details>
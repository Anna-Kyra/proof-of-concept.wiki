# Iteratie 1 (3 - ... juni)

* **Opdracht:** het maken van een infinite canvas met afbeeldingen van het Qatar museum. 
* **Core functionaliteit:** Afbeeldingen zien + website in Engels/Arabisch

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
## Principes en conventies die aanbod zijn gekomen sprint 10, 11, 12
responsive images, feature branches, pull requests, loading optimization, CLS, Performance, Client side fetching, form validation, view transitions, client side fetching, PE, pleasurable UI(animations, transitions etc), client side scripting for UX, Mobile first, refactoren, zero-state-schets, Breakdown schets

### Welke ik heb gedaan in dit project:
- Progressive enhancement: gefocust op eerst HTML en eerst de corefunctionaliteit hebben zonder JS
> Hier heb ik op gefocust in de iteratie 1 en 2. Dit kan je zien in mijn schetsen en codes in deze iteraties. Ik heb in het begin ook twee schetsen gemaakt met en zonder JS.

Links:
* [Iteratie 1](https://github.com/Anna-Kyra/proof-of-concept/wiki/Iteraties#iteratie-1-3---7-juni)
* [Iteratie 2](https://github.com/Anna-Kyra/proof-of-concept/wiki/Iteraties#iteratie-2-7---juni)
* [Ontwerpen](https://github.com/Anna-Kyra/proof-of-concept/wiki/2.-Ontwerpen)
* [Bouwen](https://github.com/Anna-Kyra/proof-of-concept/wiki/3.-Bouwen)


***

- Responsive images: op gecodeerd, maar avif en wepb werkt nogsteeds niet goed
> [Permalink](https://github.com/Anna-Kyra/proof-of-concept/blob/5baf3107f08f4fc88d4d080e7901489f35c95d12/views/index.ejs#L12-L18)

```HTML
                    <a href="#">
                        <picture>
                            <!-- <source srcset="https://fdnd-agency.directus.app/assets/<%= randomImage.image.id %>?format=avif" type="image/avif">
                            <source srcset="https://fdnd-agency.directus.app/assets/<%= randomImage.image.id %>?format=webp" type="image/webp"> -->
                            <img src="https://fdnd-agency.directus.app/assets/<%= randomImage.image.id %>" alt="<%= randomImage.title %>" height="<%= randomImage.image.height %>" width="<%= randomImage.image.width %>" loading="eager">
                        </picture>
                    </a>
```


***

- Mobile first: eerst mobile (1 kolom), tablet en desktop in media queries
> [Bouwen pagina](https://github.com/Anna-Kyra/proof-of-concept/wiki/3.-Bouwen)

***

- Refactoren: refractor opdracht bij een medestudent (Kaan)
> Heb geedit in op GitHub zelf in het sprint 12 project van Kan. Het meeste was het weghalen van witruimtes [Link naar de pullrequests](https://github.com/KaanKalmi/S12-proof-of-concept/pulls?q=is%3Apr+is%3Aclosed)

***

- Pull request: refractor opdracht bij een medestudent (Kaan)
> Heb geedit in op GitHub zelf in het sprint 12 project van Kan. Het meeste was het weghalen van witruimtes [Link naar de pullrequests](https://github.com/KaanKalmi/S12-proof-of-concept/pulls?q=is%3Apr+is%3Aclosed)

***

- Feature branches: refractor opdracht bij een medestudent (patches)
> Heb geedit in op GitHub zelf in het sprint 12 project van Kan. Het meeste was het weghalen van witruimtes [Link naar de pullrequests](https://github.com/KaanKalmi/S12-proof-of-concept/pulls?q=is%3Apr+is%3Aclosed)

***

- Breakdown schets: Veel verschillende schetsen om het infinite gedeelte te snappen
> Heb veel verschillende schetsen gehad en na feedback heb ik deze schetsen verbeterd. Ik heb daarom veel verschillende breakdown schetsen gemaakt over de feedback die ik heb gekregen met de nadruk op moeilijke dingen. Link naar [ontwerpfase](https://github.com/Anna-Kyra/proof-of-concept/wiki/2.-Ontwerpen)

- Zero-state schets: opdracht
![WhatsApp Image 2024-06-12 at 11 03 12](https://github.com/Anna-Kyra/proof-of-concept/assets/144000242/93421b23-6b17-4c05-ae42-87f911dd0f6c)
> Opdracht waar de zero state van de website is geschetst. Hierbij is ook geschreven wie de gebruiker is, wat gebruiker op de website komt doen en wat de codefunctionaliteit is. [Link naar zero-state schets](https://github.com/Anna-Kyra/proof-of-concept/wiki/2.-Ontwerpen#zero-state-schets)

***

- user testing
> heb bij de usertest 2 scenarios om te testen gezegd. Ik heb hierbij een issue aangemaakt om dit te testen, maar ik heb dit wel fysiek gedaan. 
* [Link naar usertest in wiki](https://github.com/Anna-Kyra/proof-of-concept/wiki/5.-Testen#user-test)
* [Link naar issue](https://github.com/Anna-Kyra/proof-of-concept/issues/5)

***

- Loading optimization: heb er wel over nagedacht om hier rekening mee te houden, maar ik heb een column display en hierbij weet je niet welke images in de viewport zijn en welke niet. Dus daarom zijn alle images lazy loading eager

```HTML
 <img src="https://fdnd-agency.directus.app/assets/<%= randomImage.image.id %>" alt="<%= randomImage.title %>" height="<%= randomImage.image.height %>" width="<%= randomImage.image.width %>" loading="eager">
```
> Ookal is eager de default van lazy loading heb ik wel dit toegevoegd [Permalink](https://github.com/Anna-Kyra/proof-of-concept/blob/5baf3107f08f4fc88d4d080e7901489f35c95d12/views/index.ejs#L16C28-L16C235)

***

### Waar ik nog niet aantoe gekomen ben:
- Viewtransitions: Had er nog geen tijd voor gehad, heb wel de pre CSS day gevolgd dus heb een wat beter idee hoe dit werkt
- Loading skeleton: ben daar nog niet aan toegekomen, ik beschouw dit meer als een pleasurable feature
- Pleasurable UI: heb deze sprint niet veel kunnen doen in het pleasurable UI gedeelte
- Client side fetching: ben hier niet aantoegekomen deze opdracht, form filter was bijzaak voor deze opdracht
- UML diagram: had maar 1 link en pagina, dus had voor deze opdracht geen UML diagram gemaakt
- Loading optimization: heb er wel over nagedacht om hier rekening mee te houden, maar ik heb een column display en hierbij weet je niet welke images in de viewport zijn en welke niet. Dus daarom zijn alle images lazy loading eager
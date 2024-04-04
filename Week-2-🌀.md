# Analyseer fase 1 🌀 

Aan het einde van week 1 heb ik een [Week 1 / Reflectie](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/wiki/Reflection-and-Review#week-1-) geschreven over hoe ik vond dat het ging maar ook heb ik een aantal doelen gesteld voor het begin van deze week: 

* Bugs fixen (Link kopieer knop en Hamburger menu).

* Navigatiebar voor desktop realiseren (Tip van Cyd : Desktop first)

* De toegankelijkheid van de website optimaliseren door te testen (Browserstack, Lighthouse en W3C Validator) en HTML & CSS aan te passen

Ik ben van plan om deze doelen op te splitsen in taken en die toe te voegen aan mijn TDL. 

### [Opdracht / Can I use :accessibility: ](https://github.com/Jason2426/progressive-enhancement/wiki/Can-I-Use%3F)
> De opdracht Can I use, analyseren of mijn gebruikte HTML&CSS elementen werken voor alle browsers, zo niet zijn er dan alternatieven voor of kun je dit accepteren en zo laten.

# Bouw fase 1 🌀 

Er zat een fout in mijn code waardoor het mobiele menu op de homepagina niet werkte. De .copybutton kon niet gevonden worden waardoor de code eronder voor het mobiele menu automatisch niet werd uitgevoerd 

```js 
/* Oude Code*/
document.querySelector('.copy_button').addEventListener('click', function(event) {
    event.preventDefault(); // Prevent default button behavior
```

```js 
/* Verbeterde code */ 
const copyButton = document.querySelector('.copy_button');
if (copyButton) {
    copyButton.addEventListener('click', function (event) {
        event.preventDefault(); // Prevent default button behavior


```

Na de javascript code fix heb ik de desktop navbar gemaakt. De hamburger menu stond er al maar ik ben desktop first gaan doen om verwarring te voorkomen. Ik heb hier geen spannende ontwerp veranderingen in gemaakt maar gewoon bijna de zelfde als die van RedPers nagemaakt. Zie hieronder de HTML structuur.

```html 

<nav>

    <div class="mobile-menu">
        <button class="menu_icon" aria-label="Open Menu">
        <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M20 7L4 7" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round" />
            <path d="M20 12L4 12" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round" />
            <path d="M20 17L4 17" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round" />
        </svg>
        </button>

        <img src="/images/RedPers_Logo_Cmyk_Black-1536x369.webp" class="logo-mobile">

        <svg class="search_icon" width="35px" height="35px" viewBox="0 0 24 24" fill="none"
        xmlns="http://www.w3.org/2000/svg">
        <path
            d="M15.7955 15.8111L21 21M18 10.5C18 14.6421 14.6421 18 10.5 18C6.35786 18 3 14.6421 3 10.5C3 6.35786 6.35786 3 10.5 3C14.6421 3 18 6.35786 18 10.5Z"
            stroke="#000000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
    </div>

    <div class="desktop-menu" hidden>
        <div class="first-row">
            <div class="current-date">
                <!-- JavaScript will be used to insert current date -->
            </div>
            <div class="logo">
                <img src="/images/RedPers_Logo_Cmyk_Black-1536x369.webp" class="logo_desktop">
            </div>
            <div class="newsletter">
                <button class="newsletter_button">
                    <span>Nieuwsbrief</span>
                    <svg fill="#000000" height="35" width="35" version="1.1" id="Layer_1"
                        xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"
                        viewBox="0 0 256 196.7" xml:space="preserve">
                        <path d="M127.5,194.9c12,0,21.9-8.6,24-20h-48C105.6,186.3,115.5,194.9,127.5,194.9z M207.5,134.7c-8.5-8.5-19-12.6-19-53.8
	c0-30.3-22.1-55.4-51-60.2H136c1.8-2,3-4.7,3-7.7c0-6.3-5.1-11.4-11.4-11.4c-6.3,0-11.4,5.1-11.4,11.4c0,3,1.1,5.7,3,7.7h-1.6
	c-28.9,4.8-51,29.9-51,60.2c0,41.2-10.5,45.3-19,53.8C35.9,146.2,44.1,166,60.4,166h134.2C210.9,166,219.1,146.2,207.5,134.7z
	 M10.8,69.2c0,14.5,5.3,28.5,15.1,39.8l-6.8,6.8c-11.5-12.4-18-29.1-18-46.3c0-17.3,6.6-34,18.2-46.2l6.8,6.8
	C16.1,41.1,10.8,54.6,10.8,69.2z M28,69.5c0-10.3,3.6-19.8,10.4-27.8l6.8,6.8c-4.9,6-7.4,13.1-7.4,20.8c0,7.7,2.6,15,7.4,20.8
	l-6.8,6.8C31.6,89.3,28,79.7,28,69.5z M230,30.1l6.8-6.8C248.4,35.5,255,52.1,255,69.5c0,17.2-6.5,33.9-18,46.3l-6.8-6.8
	c9.7-11.2,15.1-25.2,15.1-39.8C245.3,54.6,240,41.1,230,30.1z M217.8,96.8L211,90c4.8-5.8,7.4-13.1,7.4-20.8
	                    c0-7.6-2.6-14.8-7.4-20.8l6.8-6.8c6.8,8,10.4,17.5,10.4,27.8C228.2,79.7,224.5,89.3,217.8,96.8z" />
                    </svg>
                </button>
            </div>
        </div>
        <div class="second-row">
            <ul class="desktop-pages">
                <li><a href="/">VOORPAGINA</a></li>
                <li><a href="/binnenland">BINNENLAND</a></li>
                <li><a href="/buitenland">BUITENLAND</a></li>
                <li><a href="/columns">COLUMNS</a></li>
                <li><a href="/economie">ECONOMIE</a></li>
                <li><a href="/kunst-media">KUNST & MEDIA</a></li>
                <li><a href="/podcasts">PODCASTS</a></li>
                <li><a href="/politiek">POLITIEK</a></li>
                <li><a href="/wetenschap">WETENSCHAP</a></li>
            </ul>
        </div>
    </div>

    <section class="burger_menu_window">
        <button class="close_icon" aria-label="Close Menu">
            <svg viewBox="-0.5 0 25 25" fill="none" xmlns="http://www.w3.org/2000/svg" stroke="#000000">
                <g id="SVGRepo_bgCarrier" stroke-width="0" />
                <g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round" />
                <g id="SVGRepo_iconCarrier">
                    <path d="M3 21.32L21 3.32001" stroke="#0a0a0a" stroke-width="1.5" stroke-linecap="round"
                        stroke-linejoin="round" />
                    <path d="M3 3.32001L21 21.32" stroke="#0a0a0a" stroke-width="1.5" stroke-linecap="round"
                        stroke-linejoin="round" />
                </g>
            </svg>
        </button>

        <ul class="main_pages">
            <li><a href="/">VOORPAGINA</a></li>
            <li><a href="/binnenland">BINNENLAND</a></li>
            <li><a href="/buitenland">BUITENLAND</a></li>
            <li><a href="/columns">COLUMNS</a></li>
            <li><a href="/economie">ECONOMIE</a></li>
            <li><a href="/kunst-media">KUNST & MEDIA</a></li>
            <li><a href="/podcasts">PODCASTS</a></li>
            <li><a href="/politiek">POLITIEK</a></li>
            <li><a href="/wetenschap">WETENSCHAP</a></li>
        </ul>
        <ul class="other_pages">
            <li><a href="/colofon">Colofon</a></li>
            <li><a href="/contact">Contact</a></li>
            <li><a href="/doneren">Doneren</a></li>
            <li><a href="/meedoen">Meedoen</a></li>
            <li><a href="/over-ons">Over Ons</a></li>
        </ul>
    </section>
</nav>
```

***

# Test fase 1 🌀 

## Verbeteren toegankelijkheid

Na het afmaken van de navbar, het herstructureren van mijn HTML,CSS en het fixen van bugs ben ik gaan testen of je door de site kunt navigeren met alleen keyboard en of de elementen in de juiste volgorde worden geselecteerd. Tijdens het testen ben ik erachter gekomen dat in de HTML mijn mobiele menu en desktop menu beide nog in de HTML staan waardoor die twee keer door de paginas in de menus heen navigeert en daarna pas de rest van de pagina. Hoe ik dit ga oplossen? ? 

**/ Screenreader - Voice over test functie op MacOS 🗣️**
Ik heb de screenreader functie van apple gebruikt en getest op mijn website en die functioneert goed.


### Integratie fase 1 🌀 

Om te testen of ik semantisch HTML heb geschreven, heb ik mijn site eerst live gezet aan de hand van [Cyclic](https://www.cyclic.sh/) daarna de W3C validator test gedaan, bekijk hier het resultaat : [W3C result](https://validator.w3.org/nu/?doc=https%3A%2F%2Feasy-ruby-chiton-cap.cyclic.app%2F). Het grootste deel van de warnings gaat over het gebruik van de heading h2-h6 structuur daarnaast warnings over het geven van een alt attribuut aan images maar dit heb ik gelijk opgelost. 

***

# Analyseer fase 2 🌀 

Next TDL : 

* Lighthouse test voor beide pagina's

* 3 UI components opdracht

* Detailpage redesign / nog niet tevreden met het oude

***

# Test fase 2 🌀 

Lighthouse test voor beide paginas, mobiel en desktop.


> Voorpagina Desktop score

![Screenshot 2024-03-29 at 20 17 25](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/50cf8142-ffcd-4b61-ba27-0c44464da736)

> Mobile score 

![Screenshot 2024-03-29 at 20 35 24](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/8044b3e0-7da2-48dc-ae03-8a00cbef311e)

> Detailpage Desktop score

![Screenshot 2024-03-29 at 20 38 43](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/8d1fe265-13ce-4771-94a1-206526d03e12)

> Mobile score

![Screenshot 2024-03-29 at 20 40 23](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/fa2b0fc0-6d65-457c-8038-e4e8474dbb1d)

## Analyseer fase 3 🌀 

Over het algemeen goede scores, voor mobiel zou het nog wat beter kunnen zie hieronder de diagnostics van de Lighthouse test om de website nog beter te laten scoren. Wat me trouwens opviel is dat de scores soms verschillen als je de test opnieuw uitvoert. Lighthouse-resultaten kunnen variëren tussen testruns vanwege verschillende factoren, zoals netwerkcondities, serverprestaties, caching, externe afhankelijkheden en updates van de Lighthouse-tool zelf. Deze schommelingen zijn normaal en benadrukken het belang van het overwegen van meerdere testruns en het interpreteren van de resultaten in de juiste context. Dit verklaart dus waarom het verschilt. 

### Diagnostics for both pages 

* Avoid large layout shifts

* Enable text compression

* Minify CSS ook voor desktop 

***

# [Progressive Enhancement Opdracht ♿ ♿ 🚲](https://github.com/Jason2426/progressive-enhancement/wiki/Create-3-UI-components-with-Progressive-Enhancement)

***

# Analyseer fase 4 🌀 

Omdat ik eigenlijk niet tevreden was over het ontwerp van de detailpage ben ik er een nieuw design voor gaan maken en bouwen. Ik merkte dat de layout veel beter kon door kleine aanpassingen te doen kwa indeling en merkte ook dat het handig zou zijn om een paar knoppen met functionaliteiten toe te voegen. Bijvoorbeeld een knop om het artikel te kunnen delen, liken of eventueel te luisteren, wat goed zou zijn voor de toegankelijkheid van de website. Of ik alle knoppen werkend zou kunnen maken is nog even de vraag maar voor de opdrachtgevers is het misschien een goed idee. Zie in de volgende fase mijn designs in Figma. 

## Ontwerp fase 1 🌀 

* Mobile first design 

* Auteur word beter uitgelicht 

* Verbeterde indeling

* Extra functionaliteiten zoals de deel, luister en like knop. (Ontwerp idee voor volgende sprint)

### [Figma / Detailpage Redesign 🆕 ](https://www.figma.com/file/dUhae1ymmo9Kc4cQLDyBlu/REDPERS?type=design&node-id=70%3A194&mode=design&t=EUFL6aTawWrryy8D-1)

<img src="https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/4a0cd758-195c-4fbd-b2ff-6d16451aac13" data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="500" height="450" />


# Bouw fase 2 🌀 

Mobile first bouwen / PE 

HTML first, gelet op het schrijven van semantisch HTML wat iets simpels is maar ook belangrijk zodat het duidelijker voor de browser is waar een deel van de pagina over gaat en daarnaast maak je de website tegelijkertijd ook toegankelijker voor mensen met aandoeningen. Al veel beter gestructureerd als de [Oude HTML](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/blob/main/Old_code/Old_Detailpage_h.html). 

```html 
<section class="post">

                    <h2> <%- post[0].title.rendered %> </h2>

                    <section class="metadata">
                        <img src="<% if (post[0].avatar /* auteurs hebben nog geen foto maar misschien voor later */) { %>
                            <%= post[0].avatar  %>
                          <% } else { %>
                            /images/profile-placeholder.png
                      <% } %>" alt="Foto van auteur" class="author-img" width="15%">
                        <div class="metatext">
                            <p class="author">
                                <%= post[0].yoast_head_json.author %>
                            </p>
                            <p class="category">
                                Categorie van Artikel
                            </p>
                        </div>
                    </section>

                    <section class="main-img">
                        <img src="<%= post[0].jetpack_featured_media_url %>" class="main-article-img" alt="">
                    </section>

                    <section class="actionbar">
                        <button class="share-button">Share</button>
                        <button class="listen-button">Listen</button>
                        <button class="like-button">Like</button>
                        <time>
                            <%= new Date(post[0].date_gmt).getDate() %>
                                <%= new Date(post[0].date_gmt).getMonth() %> ,
                                    <%= new Date(post[0].date_gmt).getFullYear() %>
                        </time>
                    </section>

                    <section class="est-read-time">
                        <p class="est_read_time">Geschatte leestijd : <%=
                                post[0].yoast_head_json.twitter_misc["Geschatte leestijd"] %>
                    </section>

                    <section class="article-content">
                        <strong class="content-excerpt">
                            <%- post[0].excerpt.rendered %>
                        </strong>
                        <p class="actual-content">
                            <%- post[0].content.rendered %>
                        </p>
                    </section>

                </section>
```

### @Supports rule 
Progressive enhancement / Feature detection om te checken of bepaalde properties gesupport worden als dit zo is werken de properties zo niet word de 'Fallback style' uitgevoerd. Dit zorgt voor een betere gebruikerservaring, omdat oudere browsers nog steeds een bruikbare versie van de website zullen zien, wel zou ik dit nog uitgebreider kunnen doen door meer onderzoek te doen naar fallback styles voor de oudere browsers maar dit is in ieder geval een goed begin en ik zal dit ook doen voor mijn aankomende projecten. Ik heb het @supports element uiteindelijk toegepast op al mijn styling classes voor de detailpage / redesign, waar ik vond dat het nodig was en ook voor de andere pagina's (aparte stylesheets). Zie hieronder wat voorbeelden van mijn CSS met de @Supports rule en eventuele fallback styles. 

```css 
/* Fallback style*/
.post {
    display: block;
}

@supports(display: flex) and (flex-direction: column) {
    .post {
        display: flex;
        flex-direction: column;
    }
}
```

```css 

/* Fallback style */
h2 {
    padding-left: 20px;
    padding-right: 20px;
}

@supports (font-size: clamp(0px, 0px, 0px)) and (padding-inline: calc(1% + .1em)) {
    h2 {
        text-align: center;
        font-size: clamp(2em, 4rem, 3vw);
        /* For responsiveness */
        padding-inline: calc(2% + .3em);
    }
}

```









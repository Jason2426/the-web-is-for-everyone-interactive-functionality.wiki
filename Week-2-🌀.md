# Analyseer/Test fase 1 🌀 

## Opdracht Can I Use ?

De beste manier om een website te bouwen `Progressive Enhancement` : Bouw je website of applicatie met het principe van progressieve verbetering. Dit betekent dat je eerst een basisversie van je website ontwerpt die werkt in oudere browsers of in browsers die bepaalde elementen niet ondersteunen. Vervolgens voeg je geavanceerdere functies toe die worden verbeterd in browsers die ze ondersteunen.

Fallback strategien maken voor als elementen niet gesupport worden

## **HTML elementen** : 

1. Het 'svg' element werkt voor 98.07% van alle bestaande browsers. Als de browser (1.93%) geen SVG's support dan zal de browser het element niet herkennen dus automatisch negeren. Daarnaast word vaak het `<img>` element als alternatief gebruikt maar hier zul je niet precies hetzelfde resultaat mee krijgen want SVG's verliezen geen kwaliteit als ze groter of kleiner worden gemaakt. 

> Voorbeelden van alternatieven : 
```css
<object type="image/png" data="fallback.png">
  <svg width="100" height="100">
    <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
  </svg>
</object>
```

2. Het 'section' element werkt voor 96.83% van alle browsers. Hetzelfde wat geldt voor het svg element zal de browser ook doen bij het section element. Elementen die tussen de section staan zullen geen veranderingen meekrijgen. 
> Voorbeelden van alternatieven : Het gebruik van divs, articles of het main element zijn alternatieven maar aangezien deze op hetzelfde percentage browser word gesupport denk ik niet dat deze dan ook zouden werken. Je zult wel hetzelfde resultaat krijgen als het gebruik van een section als je een van deze alternatieven gebruikt. 

3. Het 'span' element werkt voor 96.79% van alle browsers. Ook zal dit element genegeerd worden in de browser als het dit element niet support. 
> Alternatieven : Volgends chatGPT zien er geen directe alternatieven voor het gebruik van het <span> element. Eventueel andere inline-elementen zoals strong, em, b of u kunnen overwogen worden. 

### **CSS elementen** : 

1. Het 'cubic-bezier' element werkt voor 96.78% van alle browsers. 

> Alternatieven : 

```css 
transition-timing-function: ease-out; /* Uitfaden */
transition-timing-function: ease-in; /* Infaden */
transition-timing-function: ease-in-out; /* Infaden en uitfaden */
```

```css
transition-timing-function: steps(4); /* Vier discrete stappen */
```

```css
transition-timing-function: linear; /* Constante snelheid */
```

2. Het line-clamp' element werkt ook voor 97.2% van alle browsers. Omdat deze niet op Internet Explorerer werkt en dit de minst gebruikte browser op dit moment is zou je dit zo kunnen laten maar eventuele alternatieven : 

> De onderstaande code zal niet hetzelfde resultaat hebben maar misschien is dit iets wat er het meest op lijkt. 
```css
.container {
    max-height: 3em; /* Stel de gewenste hoogte in */
    overflow: hidden; /* Verberg de overflow */
}

```

3. Het 'white-space' element werkt voor 96.85% van alle browsers. Dit element is voor een aantal browsers nog unknown wat betekent dat het niet zal werken en niet herkent zal worden door de desbetreffende browsers. 

> Alternatieven : display: inline-block, word-wrap, overflow-wrap of overflow-wrap: break-word

### **Interssante/Opvallende ontdekkingen**

* InternetExplorerer word niet meer geupdate dus nieuwere elementen zou je niet meer kunnen gebruiken op deze browser zoals scroll driven animations bijvoorbeeld en nog veel meer. 

* Als er iets niet mogelijk is zijn er meestal wel oplossingen voor met Javascript of een ander CSS element. Die zullen natuurlijk niet precies hetzelfde werken en het resultaat geven dat waar je naar zoekt. 

* De standaard/veelgebruikte HTML elementen zijn voor bijna alle browsers gelukkig wel beschikbaar

* Scroll-driven animations worden nog niet volledig ondersteund door alle browsers omdat dit nog vrij recentelijk is gerealiseerd. 

* De meest gebruikte browser op dit moment is Google Chrome door de snelheid, simpelheid en integratie met google services.

* De minst gebruikte browser op dit moment is InternetExplorer door ook de snelheid (traag), gebrek van veiligheid en gelimiteerde functies.

***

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

Na de javascript code fix heb ik de desktop navbar gemaakt. De hamburger menu stond er al maar ik ben desktop first gaan doen om verwarring te voorkomen. Ik heb hier geen spannende ontwerp veranderingen in gemaakt maar gewoon bijna de zelfde als die van RedPers nagemaakt. Zie hieronder de HTML structuur van mijn geschreven HTML.  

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

## Bouw fase en Test fase 2 🌀  
Na het maken van de desktop nav ben ik begonnen met het verbeteren van de toegankelijkheid van de website en ben ik begonnen bij de code. Door aria-labels toe te voegen en te checken of ik semantische HTML heb geschreven. 

!Probleem als je met keyboard door de site heen navigeert ga je  door het mobiele menu heen en ook de desktop menu! Hoe los ik dit op?

 - Website verbeteren voor mensen die door de website navigeren met keyboard only

 - Website verbeteren voor screenreaders

Wat zijn de meest gebruikte browser naast Chrome van dit moment en die testen in browser stack : Safari, Firefox en Edge
Layout test nu. 

# Analyseer fase 2 🌀 

# Ontwerp fase 2 🌀 



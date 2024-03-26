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

# Analyseer fase 2 🌀 

# Ontwerp fase 2 🌀 



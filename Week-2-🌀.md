# Analyseer/Test fase 1 🌀 

## Opdracht Can I Use ?

Zoek ook uit wat het element zou doen als de browser het element niet support. En eventueel alternatieven die even goed zouden werken en semantisch zijn. 

### **HTML elementen** : 

1. Het 'svg' element werkt in alle bestaande browsers. 
> Alternatieven :  proberen iets te tekenen of een IMG, PNG, JPEG kunnen gebruiken

2. Het 'section' element werkt voor alle browsers. 
> Alternatieven : <article of <div

3. Het 'span' element werkt voor alle browsers. 
> Alternatieven : <strong, <em, <a, <code of <div

***

### **CSS elementen** : 

1. Het 'cubic-bezier' element werkt voor bijna alle browsers en is voor een paar dus nog unknown. 
> Alternatieven : ease, ease-in, ease-out, steps of een lineare transitie 

2. Het line-clamp' element werkt ook voor bijna alle browsers maar nog niet voor IE en Opera Mini. 
> Alternatieven : overflow : hidden of text-overflow : elpisis

3. Het 'white-space' element werkt voor de meeste browsers maar is voor een paar nog unknown. 
> Alternatieven : display: inline-block, word-wrap, overflow-wrap of overflow-wrap: break-word


### **Interssante/Opvallende ontdekkingen**

* InternetExplorerer word niet meer geupdate dus nieuwerere elementen zou je niet meer kunnen gebruiken op deze browser zoals scroll driven animations bijvoorbeeld. 

* Als er iets niet mogelijk is zijn er meestal wel oplossing voor met Javascript of een ander CSS element. 

* De standaard/veelgebruikte HTML elementen zijn voor alle browsers gelukkig wel beschikbaar.

* Scroll-driven animations worden nog niet volledig ondersteund door alle browsers 

* De meest gebruikte browser van dit moment is Google Chrome door de snelheid, simpelheid en integratie met google services

* De minst gebruikte browser op dit moment is InternetExplorer door de snelheid, gebrek van veiligheid en gelimiteerde functies.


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



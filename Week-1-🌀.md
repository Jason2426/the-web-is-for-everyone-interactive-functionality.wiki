# Analyseer fase 1 🌀 
Met iedereen die als opdrachtgever RedPers had zijn we gaan zitten om het project bord te vullen met de gegeven userstories van de opdrachtgever en daar hebben we bij iedere userstory een korte beschrijving en voorbeelden toegevoegd. Daarnaast hebben we de 3 belangrijkste userstories in de 'In Progress' kolom geplaatst om daaraan te gaan werken de komende sprint. Bekijk hier het project board : [RedPers projectboard](https://github.com/orgs/fdnd-agency/projects/28/views/1) 🗞️ 

Dit is de huisstijl die we aan het einde van sprint 8 pas hebben meegekregen : [Red Pers huisstijl](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/files/14649363/Red.Pers.huisstijl.maart.2024_v2.pdf)


***

# Ontwerp fase 1 🌀 
Een van de zelf bedachte en gekozen userstories voor de POST opdracht van deze sprint is "Als gebruiker wil ik een artikel link kunnen kopieren en kunnen zien hoevaak deze link is gekopieerd". We zijn met onze projectcoach Justus gelijk gaan schetsen en brainstormen voor ideeen zodat we dit uiteindelijk op een goede manier kunnen realiseren. Zie hieronder de schets die we hebben gemaakt met Justus.

> Wireflow schets voor gekozen userstory : als gebruiker wil ik de link van een artikel gemakkelijk kunnen kopieren zodat ik deze kan delen met vrienden of familie. 
![image](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/cb522e01-697e-4639-89c5-44b84a55769a)

Na het schetsen met Justus heb ik een wireflow schets gemaakt van de gekozen userstory interactie, vrij simpel. Bekijk de schets hier : [Wireflow schets](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/wiki/Ontwerpen-%F0%9F%8E%A8#wireflow-userstory-interactie-schets-%EF%B8%8F)

***

# Analyseer fase 2 🌀 
Na het schetsen heb ik alles in een To Do List genoteerd zodat ik een goed overzicht had van wat ik moet gaan bouwen. Zie hieronder de To Do List die ik heb gemaakt. Simpel en duidelijk genoeg voor mezelf.

<img width="1061" alt="Screenshot 2024-03-19 at 21 12 37" src="https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/a52575fc-5c53-41d0-845d-36db83417d14">

***

# Bouw fase 1 🌀 
Ik merkte aan de HTML en CSS dat ik dit veel beter en overzichtelijker voor mezelf kon schrijven en hier ben ik dus mee begonnen. Dit was tevens de eerste taak in mijn to do list. Daarnaast heb ik ook alvast de button voor de userstory interactie toegevoegd in de HTML. Zie hieronder mijn geherstructureerde HTML. 

```html 
<main>
                <section class="post">
                    <h2> <%- post[0].title.rendered %> </h2>
                    <section class="article_information">
                        <ul>
                            <li class="author_data">
                                <%= post[0].yoast_head_json.author %>
                            </li>
                            <li class="b_point">
                                •
                            </li>
                            <li class="category_data">
                                Category
                            </li>
                            <li class="b_point">
                                •
                            </li>
                            <li class="date_data">
                                Datum geplaatst
                            </li>
                        </ul>
                    </section>
                        
                        <img src="<%= post[0].jetpack_featured_media_url %>" class="article_image">

                    <section class="rest_information">
                        <div class="link_button_section">
                            <svg width="25px" height="25px" viewBox="0 0 24 24" fill="none" color="black" xmlns="http://www.w3.org/2000/svg">
                                <path d="M14.1625 18.4876L13.4417 19.2084C11.053 21.5971 7.18019 21.5971 4.79151 19.2084C2.40283 16.8198 2.40283 12.9469 4.79151 10.5583L5.51236 9.8374" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round"/>
                                <path d="M9.8374 14.1625L14.1625 9.8374" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round"/>
                                <path d="M9.8374 5.51236L10.5583 4.79151C12.9469 2.40283 16.8198 2.40283 19.2084 4.79151C21.5971 7.18019 21.5971 11.053 19.2084 13.4417L18.4876 14.1625" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round"/>
                            </svg>
                            <button class="copy_button">Link Kopieren</button>
                        </div>
                        <p class="est_read_time">Leestijd : <%= post[0].yoast_head_json.twitter_misc["Geschatte leestijd"] %></p>
                    </section>

                        <section class="article_content">

                            <p class="content_excerpt">
                                <%- post[0].excerpt.rendered %>
                            </p>
                            <p class="actual_content">
                                <%- post[0].content.rendered %>
                            </p>
                            
                        </section>
                </section>
            </main>
```

***

# Ontwerp fase 2 🌀 

Opdracht maak een wireflow met alle mogelijke states. Zie hieronder het design voor alle mogelijke states, gemaakt in Figma. Ik heb alles zo simpel en duidelijk mogelijk proberen te houden. 

<img width="801" alt="Screenshot 2024-03-20 at 10 30 57" src="https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/assets/143999883/645a34d4-1b2f-4976-b968-44bd0660f0df">

Link naar Figma : [RedPers Figma Interaction States ⁉️ ](https://www.figma.com/file/dUhae1ymmo9Kc4cQLDyBlu/REDPERS?type=design&node-id=0%3A1&mode=design&t=CpC2jm7cmlHzoiT3-1)

***

# Bouw fase 2 🌀 

Na het herstructureren van mijn HTML & CSS ben ik de responsiveness van de site opnieuw gaan maken maar dit keer aan de hand van [CSS clamp](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) in combinatie met media queries. Ik heb uiteindelijk maar een paar media queries en daarin styling hoeven toe te voegen wat super nice is. Zie een voorbeeld hieronder waar ik CSS clamp gebruik voor de titel van het artikel. 

``` css 
h2 {
    text-align: center;
    font-size: clamp(2em, 4rem, 3vw);
    padding-inline: calc(2% + .5em);
}

```

## Test fase 1 🌀 

Tijdens het bouwen heb ik altijd de browser en inspector ook tegelijkertijd open staan en pas ik steeds styling aan om te zien of het naar mijn mening goed staat. Tijdens het responsive maken van de site ben ik dus altijd een beetje onbewust aan het testen. 

***

# Analyseer fase 3 🌀 

To Do List aangepast : 

- Add form including POST method with a button in it that copies the current URL its on to the clipboard.

- If the button in the form works completely and is tested add a hover state and a succes state ( current text change to Link copied with a check icon before or after the text.)
 
- Fix mobile and desktop styling for homepage : html, layout and font sizes

- Add Progressive scroll bar, scroll driven animation that sticks to the top for detailpage /

***

# Bouw fase 3 🌀 

Voorbeeld POST/PATCH van Justus : [Link](https://github.com/ju5tu5/the-web-is-for-everyone-interactive-functionality)*Niet gebruikt want iets te complex zou t wel kunnen toepassen*

Zie hieronder de HTML voor de link button en klik op deze [link](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/blob/67c70725459a4ee96d349faceb3e8969db381d12/public/script/script.js#L1-L26) voor de Javascript code van de button
``` html
                    <section class="rest_information">
                        <div class="link_button_section">
                            <form id="postForm" action="/post/<%= post[0].slug %>" method="POST">

                                <button class="copy_button">Link Kopieren</button>
                                <div id="copySuccess" hidden>
                                    <svg class="check_icon" width="25px" height="25px" viewBox="0 0 24 24" fill="green"
                                        xmlns="http://www.w3.org/2000/svg">
                                        <path opacity="0.5"
                                            d="M22 12C22 17.5228 17.5228 22 12 22C6.47715 22 2 17.5228 2 12C2 6.47715 6.47715 2 12 2C17.5228 2 22 6.47715 22 12Z"
                                            fill="#1C274C" />
                                        <path
                                            d="M16.0303 8.96967C16.3232 9.26256 16.3232 9.73744 16.0303 10.0303L11.0303 15.0303C10.7374 15.3232 10.2626 15.3232 9.96967 15.0303L7.96967 13.0303C7.67678 12.7374 7.67678 12.2626 7.96967 11.9697C8.26256 11.6768 8.73744 11.6768 9.03033 11.9697L10.5 13.4393L12.7348 11.2045L14.9697 8.96967C15.2626 8.67678 15.7374 8.67678 16.0303 8.96967Z"
                                            fill="#1C274C" />
                                    </svg>
                                    <span>Link gekopieerd!</span>
                                </div>
                            </form>
                        </div>
                        <p class="est_read_time">Leestijd : <%= post[0].yoast_head_json.twitter_misc["Geschatte leestijd"] %></p>
                    </section>
```

Naast het maken van de button om de link te kopieren van het artikel heb ik ook de een hamburger menu gemaakt voor mobiel en kleinere schermen zoals tablets. Voor de hamburger menu heb ik geen speciaal ontwerp gemaakt ik heb tijdens het bouwen bepaald wat ik mooi vond staan aan de hand van de huisstijl van RedPers. Ik heb het menu bijna zonder hulp van bronnen kunnen maken zie hieronder HTML en JS code voor het menu.

``` html

<svg class="menu_icon" width="35px" height="35px" viewBox="0 0 24 24" fill="none"
        xmlns="http://www.w3.org/2000/svg">
        <path d="M20 7L4 7" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round" />
        <path d="M20 12L4 12" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round" />
        <path d="M20 17L4 17" stroke="#1C274C" stroke-width="1.5" stroke-linecap="round" />
    </svg>

    <section class="burger_menu_window">

        <svg class="close_icon" width="7%" height="7%" viewBox="-0.5 0 25 25" fill="none"
            xmlns="http://www.w3.org/2000/svg" stroke="#000000">
            <g id="SVGRepo_bgCarrier" stroke-width="0" />
            <g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round" />
            <g id="SVGRepo_iconCarrier">
                <path d="M3 21.32L21 3.32001" stroke="#0a0a0a" stroke-width="1.5" stroke-linecap="round"
                    stroke-linejoin="round" />
                <path d="M3 3.32001L21 21.32" stroke="#0a0a0a" stroke-width="1.5" stroke-linecap="round"
                    stroke-linejoin="round" />
            </g>
        </svg>

        <ul class="different_pages">
            <li><a href="#"></a>VOORPAGINA</li>
            <li><a href="#"></a>BINNELAND</li>
            <li><a href="#"></a>BUITENLAND</li>
            <li><a href="#"></a>COLUMNS</li>
            <li><a href="#"></a>ECONOMIE</li>
            <li><a href="#"></a>KUNST & MEDIA</li>
            <li><a href="#"></a>PODCASTS</li>
            <li><a href="#"></a>POLITIEK</li>
            <li><a href="#"></a>WETENSCHAP</li>
        </ul>
        <ul class="other_pages">
            <li><a href="#"></a>Colofon</li>
            <li><a href="#"></a>Contact</li>
            <li><a href="#"></a>Doneren</li>
            <li><a href="#"></a>Meedoen</li>
            <li><a href="#"></a>Over Ons</li>
        </ul>
    </section>
```
> De JS code
```js 

document.addEventListener("DOMContentLoaded", function() {
    var menuIcon = document.querySelector('.menu_icon');
    var burgerMenu = document.querySelector('.burger_menu_window');
    var closeIcon = document.querySelector('.close_icon');

    menuIcon.addEventListener('click', function() {
        // Change translate position of menu icon
        menuIcon.style.transform = 'translateX(-200%)';
        // Show burger menu
        burgerMenu.style.transform = 'translateX(0)';
        // Hide menu icon
        menuIcon.hidden = true;
    });

    closeIcon.addEventListener('click', function() {
        // Change translate position of menu icon back to default
        menuIcon.style.transform = 'translateX(0)';
        // Hide burger menu
        burgerMenu.style.transform = 'translateX(-200%)';
        // Show menu icon
        menuIcon.hidden = false;
    });
});

```

***

# Analyseer fase 4 🌀 
Na het bouwen merkte ik dat er nog een aantal dingen gefixt moesten worden onder andere in het hamburger menu, de svgs zijn klikbaar maar het gebruik van buttons is beter voor de toegankelijkheid dit zal ik nog ff moeten fixen met styling. Ook de functie voor het kopieren van de link is nog niet optimaal en zal semantischer en beter kunnen. Voor mijn gevoel moet er nog veel gedaan worden en is het handig om alles weer ff op een overzichtelijk rijtje te zetten.

To Do : 

- Hamburger menu toegankelijker maken doormiddel van buttons 

- Javascript code voor de link button optimaliseren en zo semantisch mogelijk maken 

- Als deze taken gedaan zijn nieuwe taken toevoegen aan To DO.

*** 

# Bouw fase 4 🌀 

Hamburger menu gefixt > De positie van de close button werd gecentreerd omdat ik voorheen de svg een specifiek % als width en height meegaf, dit heb ik vervangen voor pixels daardoor staat die nu mooi. 

```html 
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
```

De javascript code voor de link kopieer button semantischer gemaakt en kwa functionaliteit versimpelt. 

```js 
document.querySelector('.copy_button').addEventListener('click', function(event) {
    event.preventDefault(); // Prevent default button behavior

    // Get the current URL
    var fullLink = window.location.href;

    // Copy the URL to the clipboard
    navigator.clipboard.writeText(fullLink)
        .then(function() {
            // Show success message
            copySuccess.hidden = false;
            copySuccess.style.display = 'flex';
            copySuccess.style.alignItems = 'center';
            // Hide copy button
            event.target.hidden = true;
        })
        .catch(function(err) {
            // Handle errors
            console.error('Error copying link to clipboard: ', err);
            alert('Link kopieren mislukt..');
        });
});
```
## Analyseer fase 5 🌀 
Naast het fixen van het menu en de javascript code heb ik ook een aantal styling fixes gedaan. 

Lees mijn reflectie voor week 1  > [Reflection and review Week 1 ](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/wiki/Reflection-and-Review#week-1)
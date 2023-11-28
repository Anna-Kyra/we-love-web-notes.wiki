# CHRISTOPHER
**GitHub:** https://github.com/christoph3r3w/
## HTML
### ASIDE
```HTML

        <aside class="list">
            <ul>
                <li>
                    <svg xmlns="http://www.w3.org/2000/svg" class="icon icon-tabler icon-tabler-file-typography" width="24" height="24" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M14 3v4a1 1 0 0 0 1 1h4" /><path d="M17 21h-10a2 2 0 0 1 -2 -2v-14a2 2 0 0 1 2 -2h7l5 5v11a2 2 0 0 1 -2 2z" /><path d="M11 18h2" /><path d="M12 18v-7" /><path d="M9 12v-1h6v1" /></svg>
                    <a href="#Typography">Typography</a>
                </li>
                <li>
                    
                    <svg xmlns="http://www.w3.org/2000/svg" class="icon icon-tabler icon-tabler-box-multiple" width="24" height="24" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M7 3m0 2a2 2 0 0 1 2 -2h10a2 2 0 0 1 2 2v10a2 2 0 0 1 -2 2h-10a2 2 0 0 1 -2 -2z" /><path d="M17 17v2a2 2 0 0 1 -2 2h-10a2 2 0 0 1 -2 -2v-10a2 2 0 0 1 2 -2h2" /></svg>
                    <a href="#images-media">images and media</a>
                </li>
                <li>
                    <svg xmlns="http://www.w3.org/2000/svg" class="icon icon-tabler icon-tabler-circle-plus-2" width="24" height="24" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M20.985 12.522a9 9 0 1 0 -8.475 8.464" /><path d="M16 19h6" /><path d="M19 16v6" /></svg>
                    <a href="#buttons">buttons</a>
                </li>
                <li>
                    <svg xmlns="http://www.w3.org/2000/svg" class="icon icon-tabler icon-tabler-route-2" width="24" height="24" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M3 19a2 2 0 1 0 4 0a2 2 0 0 0 -4 0" /><path d="M19 7a2 2 0 1 0 0 -4a2 2 0 0 0 0 4z" /><path d="M14 5a2 2 0 0 0 -2 2v10a2 2 0 0 1 -2 2" /></svg>
                    <a href="#navigation">navigation</a>
                </li>
                <li>
                    <svg xmlns="http://www.w3.org/2000/svg" class="icon icon-tabler icon-tabler-color-filter" width="24" height="24" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M13.58 13.79c.27 .68 .42 1.43 .42 2.21c0 1.77 -.77 3.37 -2 4.46a5.93 5.93 0 0 1 -4 1.54c-3.31 0 -6 -2.69 -6 -6c0 -2.76 1.88 -5.1 4.42 -5.79" /><path d="M17.58 10.21c2.54 .69 4.42 3.03 4.42 5.79c0 3.31 -2.69 6 -6 6a5.93 5.93 0 0 1 -4 -1.54" /><path d="M12 8m-6 0a6 6 0 1 0 12 0a6 6 0 1 0 -12 0" /></svg>
                    <a href="#colors">Colors</a>
                </li>
                <li>
                    <a href="#"></a>
                </li>
            </ul>
        </aside>

```

Voor de main navigatie van de styleguide heeft Chris `<aside>` gebruikt. Ik wist nog niet dat dit bestond, en ga dit zeker toepassen op mijn eigen navigatie die aan de linkerkant staat.

[Permalink](https://github.com/christoph3r3w/look-and-feel-living-styleguide/blob/5f192c85561438eec423cbe722a9b42714aee9e6/index.html#L35C1-L62)



## CSS
### CUSTOM PROPERTIES

```CSS

:root{
    --cp-primary:#0a3250;
    --cp-secondary:#46aa64;
    --cp-white:#ffffff;
    --cp-grey:#dfe4e5;
    --cp-tertairy:#d4e9db;
    /* padding body */
    --pb:.4fr;
    /* varriable gap */
    --vg-n:1.4rem;
    --vg-s:calc(var(--vg-n)/2);
    /* border color */
    --border-color-n:#7f8d8460;
}

```

Had van Christopher Custom properties geleerd voordat we dit hadden doorgenomen bij de workshop.

[Permalink: custom properties](https://github.com/christoph3r3w/look-and-feel-living-styleguide/blob/5f192c85561438eec423cbe722a9b42714aee9e6/styles/style.css#L35C1-L48C2)

### CUSTOM PROPERTIES - calc

```CSS

    --vg-s:calc(var(--vg-n)/2);

```

Hij heeft een `calc` gebruikt op zijn custom propertie in een custom propertie voor zijn variable gap. 
Dit erg handig om alles met elkaar goed samen te werken. Wanneer `--vg-n` verandert, blijft `--vg-s` nogsteeds de helft hiervan.

[Permalink](https://github.com/christoph3r3w/look-and-feel-living-styleguide/blob/5f192c85561438eec423cbe722a9b42714aee9e6/styles/style.css#L45C32-L45C32)


### SCROLL - proximity 
```CSS

html{
    scroll-snap-type: proximity;
    scroll-behavior: smooth;
    scrollbar-width:none ;
    scroll-padding-top: 200px;
}

```


In de styleguide heeft Chris een `scroll-snap-type: proximity;` gebruikt. Dit zorgt ervoor de 

[Permalink: proximity](https://github.com/christoph3r3w/look-and-feel-living-styleguide/blob/5f192c85561438eec423cbe722a9b42714aee9e6/styles/style.css#L53)
> The visual viewport of this scroll container may snap to a snap position if it isn't currently scrolled. The user agent decides if it snaps or not based on scroll parameters. This is the default snap strictness if any snap axis is specified. -[MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-type)

### SCROLL - padding 
```CSS

html{
    scroll-snap-type: proximity;
    scroll-behavior: smooth;
    scrollbar-width:none ;
    scroll-padding-top: 200px;
}

```

Met `scroll-padding-top: ..;` kan je met een `scroll-snap-type: proximity;` of `mandatory;` meer controle krijgen waar je wilt scrollen. Christopher heeft dit waarschijnlijk gedaan om ruimte vrij te maken voor zijn sticky logo.

[Permalink](https://github.com/christoph3r3w/look-and-feel-living-styleguide/blob/5f192c85561438eec423cbe722a9b42714aee9e6/styles/style.css#L56)

> The scroll-padding-* properties define offsets for the optimal viewing region of the scrollport: the region used as the target region for placing things in view of the user. This allows the author to exclude regions of the scrollport that are obscured by other content (such as fixed-positioned toolbars or sidebars), or to put more breathing room between a targeted element and the edges of the scrollport. - [MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-padding)

### CSS NESTING
```CSS

header{
    position: relative;
    top:0;
    width: 100%;
    


    >nav{
        width: 100%;
        display: grid;
        position: relative;
        height: 16vh;
        place-items: center;


        >:nth-child(1){
            position:absolute;
            /* left:50%; */
            /* top: 22px; */
            height: auto;
            scale: .8;
            /* display: none; */
            
        }
        >:nth-child(2){
            /* background-color: var(--cp-secondary); */
            position: absolute;
            right: 50px;
            top: 50px;
            color: var(--cp-secondary);
            scale:1.5
        }
    }
}

```

Blijkbaar kan je wanneer je selectors gebruikt met nesting de `&` onnodig maken, dus `& >` kan ook maar hoeft dus niet.

[Permalink](https://github.com/christoph3r3w/look-and-feel-living-styleguide/blob/5f192c85561438eec423cbe722a9b42714aee9e6/styles/style.css#L66-L97)

> <img width="789" alt="Scherm­afbeelding 2023-11-28 om 17 39 28" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/e70485b3-5edc-4174-b159-53cede9443fa">
- [MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting/Using_CSS_nesting)




## DOCUMENTEREN

### ReadMe
<img width="910" alt="Scherm­afbeelding 2023-11-28 om 16 50 43" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/e948c43f-fea5-4981-8a1a-2b69d25ec2e0">

Chris heeft ook voor de deeltaken een ReadMe gemaakt, inplaats van alleen de leertaken zo te documenteren. Bijvoorbeeld bij de teken opdracht ['schets-je-ontwikkeling'](https://github.com/christoph3r3w/schets-je-ontwikkeling#readme) is dit handig om te doen.

### Pages
<img width="1252" alt="Scherm­afbeelding 2023-11-28 om 20 18 57" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/1328e74e-9b65-4ecd-80a1-f2b1929b3d4c">

Wanneer je op de wiki klikt van zijn ['client-website'](https://github.com/christoph3r3w/MiddenWest-client-website/wiki) kom je op een menu van zijn pages terecht. Dit kan handig zijn als je alleen wilt refereren naar je pagina's. Dit is wat er gebeurt als je geen Home page gebruikt. Dit is overzichtelijk en zo kan de bezoek van je wiki meteen naar zijn page gaan die hij/zij zoekt.


# Akiko
**GitHub:** https://github.com/akikosophia/ 
## HTML

### Form

```HTML

            <form> 
              <button type="button"> <svg class="account-human" xmlns="http://www.w3.org/2000/svg" height="24" fill="currentColor" role="presentation" viewBox="0 0 48 48" class="mr-1 -mt-1"><path d="M24 9a8 8 0 108 8 8 8 0 00-8-8zm0 13a5 5 0 115-5 5 5 0 01-5 5z"></path><path d="M24 3a21 21 0 1021 21A21 21 0 0024 3zm-9 36.56V35c0-2.45 2.12-4.48 4.91-4.91A7.16 7.16 0 0121 30h6a7.16 7.16 0 011.09.09C30.88 30.52 33 32.55 33 35v4.56a17.85 17.85 0 01-18 0zm21-2.19V34.5a1.48 1.48 0 00-.06-.4c-.5-4-4.31-7.1-8.94-7.1h-6c-4.63 0-8.44 3.11-8.94 7.1a1.48 1.48 0 00-.06.4v2.88a18 18 0 1124 0z"></path></svg> </button>
              <button type="button"> <svg class="account-human" xmlns="http://www.w3.org/2000/svg" height="24" fill="currentColor" role="presentation" viewBox="0 0 48 48" class="mr-1 -mt-1"><path d="M24 9a8 8 0 108 8 8 8 0 00-8-8zm0 13a5 5 0 115-5 5 5 0 01-5 5z"></path><path d="M24 3a21 21 0 1021 21A21 21 0 0024 3zm-9 36.56V35c0-2.45 2.12-4.48 4.91-4.91A7.16 7.16 0 0121 30h6a7.16 7.16 0 011.09.09C30.88 30.52 33 32.55 33 35v4.56a17.85 17.85 0 01-18 0zm21-2.19V34.5a1.48 1.48 0 00-.06-.4c-.5-4-4.31-7.1-8.94-7.1h-6c-4.63 0-8.44 3.11-8.94 7.1a1.48 1.48 0 00-.06.4v2.88a18 18 0 1124 0z"></path></svg> </button>
              <button type="button"> <svg class="account-human" xmlns="http://www.w3.org/2000/svg" height="24" fill="currentColor" role="presentation" viewBox="0 0 48 48" class="mr-1 -mt-1"><path d="M24 9a8 8 0 108 8 8 8 0 00-8-8zm0 13a5 5 0 115-5 5 5 0 01-5 5z"></path><path d="M24 3a21 21 0 1021 21A21 21 0 0024 3zm-9 36.56V35c0-2.45 2.12-4.48 4.91-4.91A7.16 7.16 0 0121 30h6a7.16 7.16 0 011.09.09C30.88 30.52 33 32.55 33 35v4.56a17.85 17.85 0 01-18 0zm21-2.19V34.5a1.48 1.48 0 00-.06-.4c-.5-4-4.31-7.1-8.94-7.1h-6c-4.63 0-8.44 3.11-8.94 7.1a1.48 1.48 0 00-.06.4v2.88a18 18 0 1124 0z"></path></svg> </button>
            </article>
            <p> Deze drie buttons linken naar de profielen van de andere bijdragers aan de lijst.</p>
            <p> Code buttons:</p>
            <img src="../assets/n6QjbviJ2Z.png" alt="css-code-form-button">
            <img src="../assets/iq4DgAfOeH.png" alt="css-code-account-human">
            <img src="../assets/AFp5GuQbXM.png" alt="html-code-form">
          </form>

```

Een `<form>` element gebruik je als een soort container met verschillende input elementen.

[Permalink](https://github.com/Akikosophia/look-and-feel-living-styleguide/blob/82e3e4e9d4023857ea5b3e94a5fbe487de495418/Pages-html/Iconsbuttons.html#L115-L125)

> The `<form>` element is a container for different types of input elements, such as: text fields, checkboxes, radio buttons, submit buttons, etc. - [W3 Schools](https://www.w3schools.com/tags/tag_form.asp)

> This element formally defines a form. It's a container element like a `<section>` or `<footer>` element, but specifically for containing forms; it also supports some specific attributes to configure the way the form behaves. - [MDM web docs_](https://developer.mozilla.org/en-US/docs/Learn/Forms/Your_first_form)

## CSS

### OBJECT-FIT

```CSS

    object-fit: cover;

```

Werkt ongeveer het zelfde als `background-size: ..;`, maar dan met bijvoorbeeld een `img` of `<video>` element.

[Permalink](https://github.com/Akikosophia/look-and-feel-corporate-identity/blob/33486c95770fb93c1b6e8712d95b3795e4d16790/style.css#L128)

> The object-fit CSS property sets how the content of a replaced element, such as an `<img>` or `<video>`, should be resized to fit its container.
You can alter the alignment of the replaced element's content object within the element's box using the object-position property. - [MDM web docs_](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit?retiredLocale=nl)

## JAVASCRIPT

### Darkmode

```JS

  const theme = localStorage.getItem('theme');
  
  if (theme) { 
      document.body.classList.add('dark-mode');
  }
  
  themeToggleBtn.addEventListener('click', () => {
      document.body.classList.toggle('dark-mode');
      if (document.body.classList.contains('dark-mode')) {
          localStorage.setItem('theme', 'darkmode'); localStorage.removeItem('theme2');
      } else {
          localStorage.removeItem('theme');
      }
  });

```

Stukje JavaScript met een `.theme-toggle` voor dark/lightmode. Voor de Funda site hebben ze verschillende thema's gemaakt die verwisseld kan worden met wat voor een theme de user heeft op hun webbrowser, neem ik aan. 

[Permalink](https://github.com/Akikosophia/look-and-feel-living-styleguide/blob/82e3e4e9d4023857ea5b3e94a5fbe487de495418/Pages-html/Iconsbuttons.html#L162-L175)

### Contrast mode

```JS

  const themecontrastToggleBtn = document.querySelector('.theme-toggle-contrast');
  
  const theme2 = localStorage.getItem('theme2');
  
  if (theme2) { 
      document.body.classList.add('contrast-mode');
  }
  
  themecontrastToggleBtn.addEventListener('click', () => {
      document.body.classList.toggle('contrast-mode');
      if (document.body.classList.contains('contrast-mode')) {
          localStorage.setItem('theme2', 'contrast-mode'); localStorage.removeItem('theme');
      } else {
          localStorage.removeItem('theme2');
      }
  
  });

```

Niet alleen is e reen darkmode `.theme-toggle` aanwezig maar er is ook een voor contrast die `.theme-toggle-contrast` wordt genoemd. Dit is de modus voor mensen met kleurenblindheid. De twee teams worden met elkaar verwisselt met `localStorage.removeItem` en `if` en `else`. 
`const theme` = darkmode en `const theme2` = contrast mode.

[Permalink](https://github.com/Akikosophia/look-and-feel-living-styleguide/blob/82e3e4e9d4023857ea5b3e94a5fbe487de495418/Pages-html/Iconsbuttons.html#L178-L194)


## DOCUMENTEREN

### Forken
<img width="282" alt="Scherm­afbeelding 2023-11-28 om 22 18 46" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/5996b3b3-f8b5-4ff0-971e-590f40dba33a">

Wanneer je samenwerkt forken van je teamgenoot. Zo kan je, je eigen wiki, ReadMe etc. hebben, maar dan met de link en code van degene waarvan je het hebt geforked. 

# Jesse
**GitHub:** https://github.com/OvenMagnetron/

## HTML
### Description

```HTML

                <description>
                    <a class="name">Anna-Kyra</a><br>
                    <a class="description">Description</a>
                </description>

```

Een element voor een beschrijving, is voor de beschrijving onder de `<img>` geplaatst. Ik kon hierover niet zoveel vinden op het internet, maar wel over description list elements (`<dl>`, `<dt>` en `<dd>`), zie notitie. Deze notatie vind ik een beetje lijken hoe je een list maakt maar dan met documentatie.

[Permalink](https://github.com/OvenMagnetron/your-tribe-squad-page/blob/d6d3c193bac12c31e4c63fe1832b0f907733a888/members/index.html#L114-L117)

> The `<dl>` HTML element represents a description list. The element encloses a list of groups of terms (specified using the `<dt>` element) and descriptions (provided by `<dd>` elements). Common uses for this element are to implement a glossary or to display metadata (a list of key-value pairs). - [MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl)

### i tag

```HTML

   <i class="fa-solid fa-people-group"></i>

```

Een `<i>` tag word meestal vormgegeven als iets italics. Het is iets anders. Volgens mij hebben ze deze tag gebruikt als een soort `<span>`.

[Permalink](https://github.com/OvenMagnetron/your-tribe-squad-page/blob/d6d3c193bac12c31e4c63fe1832b0f907733a888/members/index.html#L200C17-L200C57)

> The `<i>` HTML element represents a range of text that is set off from the normal text for some reason, such as idiomatic text, technical terms, taxonomical designations, among others. Historically, these have been presented using italicized type, which is the original source of the `<i>` naming of this element. - [MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i)

> The `<i>` tag defines a part of text in an alternate voice or mood. The content inside is typically displayed in _italic_. - [W3 schools](https://www.w3schools.com/tags/tag_i.asp#:~:text=The%20tag%20defines%20a,is%20typically%20displayed%20in%20italic.)

## CSS

### Unset

```CSS

a {
    color: unset;
    cursor: pointer;
    text-decoration: unset;
}

```

Voor de a tag is er gebruik gemaakt van `color: unset;` en `text-decoration: unset;`. Dit is zodat die algemene vormgeving voor een link in de webbrowser ongedaan wordt gemaakt.

[Permalink](https://github.com/OvenMagnetron/your-tribe-squad-page/blob/d6d3c193bac12c31e4c63fe1832b0f907733a888/styles/style.css#L51-L55)

> The unset CSS keyword resets a property to its inherited value if the property naturally inherits from its parent, and to its initial if not. In other words, it behaves like the inherit keyword in the first case, when the property is an inherited property, and like the initial keyword in the second case, when the property is a non-inherited property.
unset can be applied to any CSS property, including the CSS shorthand property all. - [MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/CSS/unset)

### MATCH-PARENT

```CSS

    text-align: -webkit-match-parent;

```

Is blijkbaar ongeveer hetzelfde als inherit, maar dan meer gecalculeerd met de parents direction. Wordt nog niet goed ondersteunt en heeft nog een `-webkit` nodig.

[Permalink](https://github.com/OvenMagnetron/your-tribe-squad-page/blob/d6d3c193bac12c31e4c63fe1832b0f907733a888/styles/style.css#L75)

> Similar to inherit, but the values start and end are calculated according to the parent's direction and are replaced by the appropriate left or right value. - [MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align)

### MARGIN BLOCK

```CSS

    margin-block-end: 0.50em;

```

Heeft te maken met de margin in verhouding met hoe de schrijf richting/modus is.

[Permalink](https://github.com/OvenMagnetron/your-tribe-squad-page/blob/d6d3c193bac12c31e4c63fe1832b0f907733a888/styles/style.css#L156C2-L156C2)

> The margin-block-end CSS property defines the logical block end margin of an element, which maps to a physical margin depending on the element's writing mode, directionality, and text orientation. - [MDN web docs_](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-block-end).

Heb hier ook van geleerd hoe `writing-mode: ..;` werkt.


### DARKMODE - custom properties

```CSS

body.dark {
    --body-color: #18191a;
    --sidebar-color: #242526;
    --primary-color: #3a3b3c;
    --primary-color-light: #3a3b3c;
    --toggle-color: #fff;
    --text-color: #ccc;
}

```

Speciale custom properties voor darkmode, zie [JavaScript - Darkmode](https://github.com/Anna-Kyra/we-love-web-notes/wiki/Leren-van-anderen/_edit#darkmode-1).

[Permalink](https://github.com/OvenMagnetron/oba/blob/73b8fd0258fd2840e060a88a76e7259e82ac05d8/styles/style.css#L55-L62C2)

## JAVASCRIPT
### NAVBAR
```JS

const body = document.querySelector('body'),
  sidebar = body.querySelector('nav'),
  toggle = body.querySelector(".toggle"),
  searchBtn = body.querySelector(".search-box"),
  modeSwitch = body.querySelector(".toggle-switch"),
  modeText = body.querySelector(".mode-text");




toggle.addEventListener("click", () => {
  sidebar.classList.toggle("close");
})


searchBtn.addEventListener("click", () => {
  sidebar.classList.remove("close");
})

```

Hier staat hoe Jesse zijn navaar vouwbaar heeft gemaakt. Dit doet hij met behulp van een `classList.toggle` met als class `close`.

[Permalink](https://github.com/OvenMagnetron/oba/blob/73b8fd0258fd2840e060a88a76e7259e82ac05d8/scripts/script.js#L1-L15)

### Darkmode

```JS

modeSwitch.addEventListener("click", () => {
  body.classList.toggle("dark");


  if (body.classList.contains("dark")) {
    modeText.innerText = "Light mode";
  } else {
    modeText.innerText = "Dark mode";


  }

```

Hier is de mogelijkheid om met een modeSwitch darkmode te toggelen. Hier gebruikt hij ook een `classList.toggle` met als class `dark`.

[Permalink](https://github.com/OvenMagnetron/oba/blob/73b8fd0258fd2840e060a88a76e7259e82ac05d8/scripts/script.js#L17-L25)

## DOCUMENTEREN

### EMOTIES!!!

<img width="312" alt="Scherm­afbeelding 2023-11-28 om 23 24 28" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/b308a5b1-5dc7-45b3-a870-02e40d88504f">

In de wiki van de squad page zijn de titels van de DLC pages met passende emoticons versierd. Dit maakt het menu nog overzichtelijker eigenlijk.



# Eigen evaluatie

## CSS

### BEFORE - AFTER
```CSS

pre::before {
  content: "HTML";
  font-size: 0.8em;
  color: #272932;
  position: absolute;
  top: 0.4em;
  right: 0.4em;
}

```

Ik maak veel gebruik van pseudo elementen zoals `::before` en `::after`. Dit is veel voorkomende code, maar ik heb het niet echt terug gezien bij anderen (ik kan er ook overheen hebben gelezen).

[Permalink](https://github.com/KaanKalmi/look-and-feel-living-styleguide/blob/0458dcc84b410a944459036c5fc6431a75b5d14a/css/style.css#L185-L192C2)


### BRIGHTNESS
```CSS

  filter: brightness(120%);

```

Filter met een brightness percentage vond ik erg handig om te gebruiken bij de hover en active states van bijvoorbeeld mijn buttons.

[Permalink](https://github.com/KaanKalmi/look-and-feel-living-styleguide/blob/0458dcc84b410a944459036c5fc6431a75b5d14a/css/style.css#L258)


## Documenteren

### `<Code>`
Ik heb gezien dat wanneer mensen code in hun wiki willen zetten er een screenshot word gebruikt. Er wordt niet gebruik gemaakt van de `<code>` en de ` ```CSS haakjes ``` ` waarmee je dit schoon kan documenteren. Al moet ik zeggen dat ik hier ook pas achter kwam hoe je dit gebruikt in deze opdracht :). Dus ik kon hier eigenlijk wel goed oefening met mijn documentatie.

Hieronder toch nog wel een screenshot van wat ik precies bedoel.

<img width="214" alt="Scherm­afbeelding 2023-11-28 om 21 57 41" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/e7c8f17e-fb9d-4b4c-a48e-15e9b188e910">
<img width="257" alt="Scherm­afbeelding 2023-11-28 om 21 58 21" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/1681c8ce-12d8-4aee-9bdc-7aa35d87066d">

> video met uitleg hierover: https://www.youtube.com/watch?v=4gPJV96fvno

### Sidebar
<img width="312" alt="Scherm­afbeelding 2023-11-28 om 22 26 06" src="https://github.com/Anna-Kyra/we-love-web-notes/assets/144000242/f48bd5a4-a0de-4e3c-8d24-0f35a635fcee">

Dit heb ik van iemand uit mijn eigen groepje geleerd: het maken van een 'sidebar' bij je wiki. Zo is er overzichtelijk een menu te vinden, van bijvoorbeeld de DLC die ik nu altijd in mijn Sidebar wil zetten.



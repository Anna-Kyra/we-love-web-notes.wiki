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

## CSS

## DOCUMENTEREN

# Patrick
**GitHub:** https://github.com/Patrickkhr/

## HTML

## CSS

## DOCUMENTEREN


# Eigen evaluatie
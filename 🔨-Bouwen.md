## ❗ Informatie ❗ 
Voor het project ben ik mobile-first gaan bouwen. Ik heb dit echt voor het eerst gedaan, voorheen begon ik eerst met het bouwen voor de desktop en dan voor de tablet en mobiel. Mobile-first bouwen vond ik heel spannend omdat ik hier eerder niet zo mee bezig was. Uiteindelijk vond ik mobile-first bouwen zoveel makkelijker. 

## 📖 Content
Voor mobile-first heb ik gebruik gemaakt van Polypane. Dit is een browser waarin je je website kan testen op verschillende scherm groottes. Ik ben begonnen bij de kleinste mobiel waar ik eerst de navigatie heb gebouwd. Ik heb eerst de navigatie gebouwd met een animatie wat ik eigenlijk niet had moeten doen. Ik had eerst alle content erin moeten zetten en als laatste pas de animaties moeten toevoegen. Tijdens de eerste code/design review kreeg ik dit ook als issue ingeschoten dat het het beste is om eerst alle content in de website te plaaten, dan te gaan stylen en dan alle coole dingen erin te gaan zetten. Nadat ik de feedback had gekregen ben ik meteen doorgegaan met alle content in de website te zetten en vanaf bovenaan te beginnen met stylen. Ik heb de website verdeeld met HTML Semantiek. Dus de html heeft een nav, header, main en een footer. Daarbinnen in heb ik alles onderverdeeld in sections.

## 👘 Stylen
Tijdens het stylen ben ik eigenlijk stuk voor stuk gaan werken. Ik was ook het langst bezig met de website te stylen dan dat ik bezig was met JavaScript. Ik ben eerst begonnen met de navigatie verder afmaken. Nadat ik dat had afgemaakt ben ik doorgegaan met de header. Met de header was ik ook vrij lang bezig omdat de afbeelding niet dezelfde grootte bleef houden, ondanks dat ik uitzoomde en omdat er tekst op de afbeelding staat die ook niet mocht bewegen wanneer je de website uitzoomd. Na heel wat research en proberen is het me uiteindelijk gelukt. Stap bij stap heb ik steeds meer content gestyled en heb ik eigenlijk grotendeels alles zelf gedaan zonder tutorials te kijken. Puur alleen Googlen en informatie opzoeken op css-tricks en andere handige websites. Hier ben ik ook zeer trots op.

## ✳️ Custom properties
The Valley had ook een huisstijl die we natuurlijk op de website moesten laten zien. We moesten rekening houden met een aantal dingen; het logo, typografie, kleuren, iconen en buttons. Van al deze verschillende elementen heb ik custom properties gemaakt in mijn css. Zo is mijn code meer geordend en hoef ik niet heen en weer te kijken naar het Figma bestand. Hieronder een voorbeeld:
```css
/* FONTS */
/* Used for paragraphs */
@font-face {
    font-family: Montserrat-Regular;
    src: url(../font/Montserrat-Regular.ttf);
}

/* Used for headings */
@font-face {
    font-family: Montserrat-Bold;
    src: url(../font/Montserrat-Bold.ttf);
}
@font-face {
    font-family: Martel-Light;
    src: url(../font/Martel-Light.ttf);
}
@font-face {
    font-family: Martel-Bold;
    src: url(../font/Martel-Bold.ttf);
}

/* CUSTOM PROPERTIES */
:root {

    /* Colours */
    --valley-red: #E02C35;
    --valley-white: #FDFAF6;
    --valley-grey: #F4F4F5;
    --valley-black: #222222;

    /* BREAKDOWN */

    /* Headings */
    --heading-line-height: 120%;
    --heading-letter-spacing-montserrat: -3.5%;
    --heading-letter-spacing-martel: 0%;

    /* Paragraphs */
    --paragraph-line-height: 140%;
    --paragraph-letter-spacing: -3.5%;

    /* Font sizes */
    --size-96-px: 96px;
    --size-72-px: 72px;
    --size-70-px: 70px;
    --size-60-px: 60px;
    --size-48-px: 48px;
    --size-42-px: 42px;
    --size-36-px: 36px;
    --size-32-px: 32px;
    --size-28-px: 28px;
    --size-24-px: 24px;
    --size-20-px: 20px;
    --size-16-px: 16px;
    --size-12-px: 12px;
}

``` 

## 👩🏼‍💻 Media-queries
Ik heb al meerdere keren aan mijn leraar verteld dat ik media-queries erg lastig vind. In de weken van the-startup-responsive-interactive-website hebben we ook weer een les gehad over media-queries. Ook kregen we een We ❤️ Web workshop waarin er meer werd verteld over de regels van een responsive website. Ik vond alle informatie erg leerzaam en heb dit ook genoteerd aangezien dit iets is wat ik zeker nodig had voor het project. Na de extra lessen was het me ook duidelijker hoe media-queries werken. Ik heb media-queries gebruikt voor de tablet, hieronder een voorbeeld: 
```css
@media only screen and (min-width: 30em) {

    /* Navigation */
    .sticky-nav {
        padding: 1.75em 0;
    }
    
    .logo-valley-white {
        top: 10px;
        left: 10px;
        width: 100px;
    }

    /* Introduction */
    .case-study-title {
        font-family: Montserrat-Bold;
        color: var(--valley-white);
        margin-top: -6em;
        padding: 1em;
    }
    
    .case-study-title > h3 {
        font-size: var(--size-48-px);
        line-height: var(--heading-line-height);
        letter-spacing: var(--heading-letter-spacing-montserrat);
    }
```

## 🐭 Animaties
### Navigatie
Ik heb een aantal animaties toegevoegd. De eerste is voor de navigatie. De navigatie is eerst transparant en wanneer je scrolled krijgt de navigatie een achtergrond kleur. Ik heb de zwarte kleur van The Valley gebruikt als achtergrond kleur. Ik heb een YouTube video hiervoor gebruikt: [Transparent Sticky Navbar on Scroll](https://www.youtube.com/watch?v=sSGEz_IYLDQ). De code hieronder is jQuery. Het wordt niet aangeraden om dit te doen omdat JavaScript al advanced genoeg is, dus dit met JavaScript bouwen had veel beter geweest, maar uit tijdnood heb ik het zo gehouden.
```js
let gap = 50;

$(document).ready(function(){
    $(window).bind('scroll', function(){
        if ($(window).scrollTop() > gap){
            $('nav').addClass('active');
        } else {
            $('nav').removeClass('active');
        }
    });
});
```

### Scroll animatie (Intersection Observer)
Als 2e had ik nog een scroll animatie gemaakt. Wanneer je naar beneden scrolled kom je meer van de content te zien omdat het erin fade. Dit had ik gedaan door middel van een Intersection Observer. Tijdens de code/design review had Joost dit als tip meegegeven aan Roelie en dit vond ik ook heel handig omdat ik ook zo'n animatie wilde op mijn website. Hier heb ik ook een YouTube video voor gekeken omdat ik nog nieuw ben met JavaScript: [Subtle, yet Beautiful Scroll Animations](https://www.youtube.com/watch?v=T33NN_pPeNI&list=PLGO3cOZ_7WmfefmtahDavVIRRe4ZsaMGT&index=2). 
```js
const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
        console.log(entry)
        if (entry.isIntersecting) {
            entry.target.classList.add('show');
        } else {
            entry.target.classList.remove('show');
        }
    });
});

const hiddenElements = document.querySelectorAll('.hidden');
hiddenElements.forEach((el) => observer.observe(el));
```

### Counting numbers animation
Op de website staan er ook een aantal nummers bij facts & figures (de zwarte blokjes). Ik had het idee om deze nummers te animeren dat wanneer je de blokjes ziet op je scherm, de nummers gaan beginnen te tellen. Helaas heb ik deze animatie uiteindelijk niet toegevoegd aan de website. Dit komt omdat er een aantal nummers een te groot aantal had waardoor het maar bleef doortellen. Dit vond ik niet mooi staan. De code heb ik nog wel in de html maar dan in comments. Zo kan ik het laten in een ander project nog gebruiken. Ook hier heb ik een YouTube video voor gebruikt: [Responsive Number Counting Animation](https://www.youtube.com/watch?v=FaMW-CtExrs).
```js
let valueDisplays = document.querySelectorAll(".num");
let interval = 2000;

valueDisplays.forEach(valueDisplay => {
     let startValue = 0;
     let endValue = parseInt(valueDisplay.getAttribute("data-val"));
    
     let duration = Math.floor(interval / endValue);
     let counter = setInterval(function(){
         startValue += 1;
         valueDisplay.textContent = startValue;
         if (startValue == endValue) {
             clearInterval(counter);
         }
     }, duration);
});
```

### Carousel
Als laatste had ik nog een carousel toegevoegd op de website. Dit was een richtlijn van de opdracht. Er waren twee foto's met een previous en next button. Als je next klikt dan zie je de volgende foto. Ik vond dit gedeelte best pittig. Ik heb hier ook een YouTube video voor gebruikt: [How To Create An Animated Image Carousel With CSS/JavaScript](https://www.youtube.com/watch?v=9HcxHDS2w1s)
```js
const buttons = document.querySelectorAll("[data-carousel-button]")

buttons.forEach(button => {
  button.addEventListener("click", () => {
    const offset = button.dataset.carouselButton === "next" ? 1 : -1
    const slides = button
      .closest("[data-carousel]")
      .querySelector("[data-slides]")

    const activeSlide = slides.querySelector("[data-active]")
    let newIndex = [...slides.children].indexOf(activeSlide) + offset
    if (newIndex < 0) newIndex = slides.children.length - 1
    if (newIndex >= slides.children.length) newIndex = 0

    slides.children[newIndex].dataset.active = true
    delete activeSlide.dataset.active
  })
})
```
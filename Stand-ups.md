# 15/05

1. Wat heb je gedaan?

Vandaag hebben we uitleg gekregen over feature branches. We hebben met zijn drieen verschillende features bedacht waar we aan willen werken zodat we onze site kunnen verbeteren. We hebben besloten om met Eva's basis verder te gaan werken om hiermee een kleine headstart te hebben op het begin van de site.

2. Wat ga je vandaag doen?

We gaan een feature branch aanmaken en daarna werken aan de issues die we hebben neergezet in de project board.

## Code afspraken

Ook hebben we wat algemene code afspraken gemaakt, zodat de code in de basis mooi en logisch blijft.
Goed gebruik van spaties en witte regels voor overzicht

``` css
// Zoals het moet
.main__index--overlay h2 {
  margin: 0.2em 0;
}

.main__index--overlay p {
  font-size: 1em;
}

// Zoals het niet moet
.main__index--overlay h2{
  margin: 0.2em 0;
}
.main__index--overlay p{
  font-size: 1em;
}
```

* Bij JavaScript code moet altijd een comment met uitleg

``` js
// Zoals het moet
// Laat het laad element zien als JavaScript het doet
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "block";
  });

  // Haal het laad element weg wanneer de DOM content geladen is
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "none";
  });

// Zoals het niet moet
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "block";
  });

  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "none";
  });
```

* Code formatting door middel van 2 space indents

``` html
// Zoals het moet
      <nav class="navigation__pc">
        <ul class="navigation__pc--list">
          <li><a class="menu__item" href="#">Over ons</a></li>
          <li><a class="menu__item" href="/overzicht">Overzicht</a></li>
          <li><a class="menu__item" href="/faq">FAQ</a></li>
          <li><a class="menu__item" href="#">Contact</a></li>
        </ul>
      </nav>

// Zoals het niet moet
      <nav class="navigation__pc">
      <ul class="navigation__pc--list">
            <li><a class="menu__item" href="#">Over ons</a></li>
            <li><a class="menu__item" href="/overzicht">Overzicht</a></li>
            <li><a class="menu__item" href="/faq">FAQ</a></li>
            <li><a class="menu__item" href="#">Contact</a></li>
      </ul>
      </nav>
```

* Class naming

``` html
// Zoals het moet
.block__element--modifier

// Bijvoorbeeld
.service__info
.service__info--active
// etc.

// Zoals het niet moet
.random-naam

// Bijvoorbeeld
.item
.item-ding
// etc.
```

# Stand up 2
## Wat heb je gedaan?

Koen: Ik heb ook view transitions toegevoegd.
Ryan: Ik heb het formulier aangepast.
Eef: Ik view transitions toegevoegd, en geprobeerd de loading state te doen op de like maar dit is (nog) niet gelukt.
Wat ga je nog doen?

Koen: Ik ga verder met de andere feature issues.
Ryan: Ik ga ook verder met de andere feature issues, en misschien nog wat verder op het formulier.
Eef: Verder met de loading state, en misschien daarna wat werken aan form validation of de contact/over ons pagina maken.
Loop je ergens vast?
Koen: Ja met mezelf, maar niet met de code.
Ryan: Nog niet, maar dat zal vast nog komen.
Eef: Ja, de loading state. Maar ik heb nog niet àlles geprobeerd, dus ik ga gewoon vrolijk door.

## Sprint Review eerste week

### Wat willen jullie opleveren?

Een complete website voor de Hallen, die alle pagina's heeft die op het UML diagram staan en die zo goed als helemaal werkt, voor zover dit haalbaar is.
Hoe ver zijn jullie?

Pretty darn close, er missen nog 2 pagina's, deze staan voor komende week op de planning. Ryan en Koen werken verder aan de features die nog wat verbetering nodig hebben, zoals het formulier en de loading state.
Wat moet er nog gedaan worden?

    De contact en over ons pagina moeten gemaakt worden
    Een placeholder voor initiatief images die niet laden
    Een loading state op de like interactie
    Werkende radio buttons op het formulier
    Algemene formulier verbteteringen

### Hoe gaat de samenwerking?

De samenwerking gaat goed, we overleggen vaak samen in de teamschat en helpen elkaar met vragen.
Wat kan er beter?
We moeten het project board duidelijker verdelen en assignen. Ook gaan we hem beter invullen, want nog niet alles staat er in

## Stand up 3
Wat heb je gedaan?

Koen: Ik ben begonnen met de JavaScript deeltaak, maar ik ben nog niet met de leertaak bezig geweest.
Ryan: Ik ben nu bezig met de placeholder voor images, voor de leertaak ben ik nu daar mee bezig.
Eef: Ik heb aan de loading state gewerkt, server.js refactored met wat bugfixes, en de contact pagina gemaakt.

### Wat ga je nog doen?

Koen: Ik ga mijn best doen om de loading states op knoppen te doen.
Ryan: Voor de deeltaak kijk ik wat ik kan doen zodat het in de leertaak past.
Eef: Ik ga de over ons pagina maken, werken aan de deeltaak, en dit hopelijk in de leertaak toepassen.

### Loop je ergens vast?

Koen: Ja, bij de pull requests, maar dit doen we vrijdag samen.
Ryan: Nee.
Eef: Neee!

# 📅 17-05-2024 | Sprint Review eerste week
## Wat willen jullie opleveren?

Een complete website voor de Hallen, die alle pagina's heeft die op het UML diagram staan en die zo goed als helemaal werkt, voor zover dit haalbaar is.

## Hoe ver zijn jullie?

Pretty darn close, er missen nog 2 pagina's, deze staan voor komende week op de planning. Ryan en Koen werken verder aan de features die nog wat verbetering nodig hebben, zoals het formulier en de loading state.
Wat moet er nog gedaan worden?

- De contact en over ons pagina moeten gemaakt worden
- Een placeholder voor initiatief images die niet laden
- Een loading state op de like interactie
- Werkende radio buttons op het formulier
- Algemene formulier verbteteringen

## Hoe gaat de samenwerking?

De samenwerking gaat goed, we overleggen vaak samen in de teamschat en helpen elkaar met vragen.

## Wat kan er beter?

We moeten het project board duidelijker verdelen en assignen. Ook gaan we hem beter invullen, want nog niet alles staat er in.

# 📅 24-05-2024 | Sprint Review tweede week

## Wat willen jullie opleveren?

Een complete website voor de Hallen, die alle pagina's heeft die op het UML diagram staan en die zo goed als helemaal werkt, voor zover dit haalbaar is.

## Hoe ver zijn jullie?

Nog dichterbij dan vorige week. Alleen de over ons pagina mist nog, en we zijn aan het werken aan een search bar, pagination en filters.

## Wat moet er nog gedaan worden?

- De over ons pagina moeten gemaakt worden
- Werkende radio buttons op het formulier
- Filter menu toevoegen
- Search bar refinen

## Hoe gaat de samenwerking?

De samenwerking gaat goed, we overleggen vaak samen in de teamschat en helpen elkaar met vragen.

## Wat kan er beter?

Koen zegt, meer dedication tonen aan mezelf 😆 ik (eef) vind op zich dat het hartstikke goed gaat tot nu toe.

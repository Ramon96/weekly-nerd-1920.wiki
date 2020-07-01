Tijdens de workshop van Sanne liet hij zien hoe je met perspectief diepte kon krijgen. 
Hij zei dat hij er niet al te diep op in ging, dus.... Dan kan ik er lekker onderzoek naar doen :)

## De Kubus
Een manier waarop ik iets het beste leer te begrijpen is door het gewoon te doen, dus ik zet meteen een [codepen](https://codepen.io/pen/) op waar ik lekker in kan klooien. 

Laat ik heel simpel beginnen door een kubus te maken. 

Een kubus heeft kanten.
Voorkant, zijkant achterkant bovenkant etc.

Dus daar begin ik mee in html.

```html
<div class="pov">
  <div class="cube">
    <div class="front">1</div>
    <div class="back">2</div>
    <div class="right">3</div>
    <div class="left">4</div>
    <div class="top">5</div>
    <div class="bottom">6</div>
  </div>
</div>

```

Hier kon ik het al niet meer zelf uit m'n hoofd dus ben ik wat bronnen gaan raadplegen. 
Ik vond een geweldig voorbeeldje van een kubus die ik probeer te bouwen. 

[Cube](https://3dtransforms.desandro.com/cube)

Wat ik hier uit heb gehaald is dat ik me nu bezig moet houden met het opbouwen van een scene waar ik perspectief in afhandel.

```css
.pov {
  width: 200px;
  height: 200px;
  perspective: 600px;
}

.cube {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
}

.cube > div {
  position: absolute;
  width: 200px;
  height: 200px;
}

.front {
  transform: rotateY(0deg);
}
.right {
  transform: rotateY(90deg);
}
.back {
  transform: rotateY(180deg);
}
.left {
  transform: rotateY(-90deg);
}
.top {
  transform: rotateX(90deg);
}
.bottom {
  transform: rotateX(-90deg);
}
```

Nu ziet onze kubus er zo uit:

![begin kubus](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/beginning%20cube.png?raw=true)

Het lijkt net alsof er nog niks is gebeurd..
Dit komt omdat de zijkanten zo recht staan dat ze haast onzichtbaar zijn.
Zodra we de hoeken een diepte geven met translatez(100px), krijgen we al diepte te zien.

![kubus met translateZ](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/cube%20with%20translatez.png?raw=true)

Nu lijkt het me een goed idee om eens met de waardes te spelen om te zien wat er gebeurd.
Ik merk dat als ik de waarde van het perspectief hoger zet, de kubus minder diep lijkt.
Als ik de waarde lager zet, dan lijkt de kubus veel dieper te worden.

![minder perspectief](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/less%20perspective.png?raw=true)
![meer perspectief](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/more%20perspective.png?raw=true)

Ook de diepte moet kloppen.
Zet ik de waardes te hoog, dan vertrekken mijn zijkanten. Zet ik ze te laag, dan schuift alles in elkaar.

![meer translateZ](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/more%20translatez.png?raw=true)
![minder translateZ](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/less%20translatez.png?raw=true)

Nu kunnen we met javascript de kubus naar een kant laten draaien.

Nu is het tijd voor wat javascript.

Eerst definieer ik in de css hoe de kubus gedraaid moet zijn als die kant actief is. 

```css
.cube.show-front  { transform: translateZ(-100px) rotateY(   0deg); }
.cube.show-right  { transform: translateZ(-100px) rotateY( -90deg); }
.cube.show-back   { transform: translateZ(-100px) rotateY(-180deg); }
.cube.show-left   { transform: translateZ(-100px) rotateY(  90deg); }
.cube.show-top    { transform: translateZ(-100px) rotateX( -90deg); }
.cube.show-bottom { transform: translateZ(-100px) rotateX(  90deg); }
```

Vervolgens hebben we knoppen nodig waar we op kunnen drukken.
```html
<form class='buttons'>
  <input type="radio" name="rotate" value="front" checked> 1
  <input type="radio" name="rotate" value="back"> 2
  <input type="radio" name="rotate" value="right"> 3
  <input type="radio" name="rotate" value="left"> 4
  <input type="radio" name="rotate" value="top"> 5
  <input type="radio" name="rotate" value="bottom"> 6
</form>
```

ook willen we een transform transition op de kubus zetten, zodat hij smooth animeert.

In de javascript doen we eigenlijk niet heel erg veel.
We kijken welke kant er `checked` is (standaard 1) en voegen aan de kubus de class. show-`value van de selected radio button` toe.

```javascript
var cube = document.querySelector('.cube');
var radioGroup = document.querySelector('.buttons');
var currentClass = '';

function changeSide() {
  var checkedRadio = radioGroup.querySelector(':checked');
  console.log(checkedRadio)
  var showClass = 'show-' + checkedRadio.value;
  if ( currentClass ) {
    cube.classList.remove( currentClass );
  }
  cube.classList.add( showClass );
  currentClass = showClass;
}


changeSide();

radioGroup.addEventListener( 'change', changeSide );
```

## De carousel van Sanne
Toevallig heeft de man die het voorbeeldje hierboven heeft geschreven ook een uitleg over de carousel van Sanne. (Hier word ik heel blij van; hoe goed Sanne ook zijn best gedaan had om zijn proces uit te leggen, was het mij nog niet helemaal duidelijk. Al doende leert men).

Ik moet Sanne credit geven voor hoe hij zoveel mogelijk controle probeert te hebben over zijn werk.
Sanne zet graag zoveel mogelijk waardes in variabelen, zodat hij met deze waardes kan spelen. Super slim, vooral als je met CSS aan het klooien bent.

Goed, voor de carousel heb ik het volgende voorbeeld gebruikt.
[Carousel](https://3dtransforms.desandro.com/carousel)

We beginnen weer met wat html.
De html moet het volgende bevatten:
* point of view 
* Carousel container
* Carousel cellen.

```html
<div class="pov">
  <div class="carousel">
    <div class="cell">1</div>
    <div class="cell">2</div>
    <div class="cell">3</div>
    <div class="cell">4</div>
  </div>
</div>
```

Done.

Het volgende wat ik wil doen is net als de kubus een perspectief opzetten en de cellen stylen.

```css
.pov{
/* width is cell width + gap   */
  width: 220px; 
/* zelfde geld voor de height   */
  height: 220px;
  perspective: 1000px;
  position: relative;
}

.carousel{
  width: 100%;
  height: 100%;
  position: absolute;
  transform-style: preserve-3d;
}

.cell{
  width: 200px;
  height: 200px;
  position: absolute;
/*  Dit geeft elke cel 20px gab 10+10=20  */
  left: 10px;
  top: 10px;
}

```

Nu moet ik de cellen draaien.
Dit is best makkelijk.
Een cirkel is 360 graden. 
we hebben momenteel 4 cellen.
Dus 360 / 4 is 90.
Elke cel moet dus met 90 graden gedraaid worden.

```css
.cell:nth-child(1){
  transform: rotateY(  0deg);
  background: rgba(255, 0, 0, 0.5)
}


.cell:nth-child(2){
  transform: rotateY(  90deg);
    background: rgba(0, 255, 0, 0.5)
}


.cell:nth-child(3){
  transform: rotateY(  180deg);
    background: rgba(0, 0, 255, 0.5)
}


.cell:nth-child(4){
  transform: rotateY(  270deg);
  background: rgba(255, 255, 0, 0.5)
}
```

Omdat een carousel rond moet zijn, moeten we uitrekenen wat de afstand zou zijn van elke cel naar het middenpunt.
Daar kunnen we tanges voor gebruiken.

![wat we moeten bereken](https://3dtransforms.desandro.com/img/diagram.png)

Ik ben niet goed in wiskunde, maar gelukkig is javascript dat wel.
var r = Math.round( ( 220 / 2 ) /  Math.tan( Math.PI / 4 ) );

console.log(r)

Dat begint al ergens op te lijken!

![carousel](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/carousel.png?raw=true)

### Draaien van de carousel

Ik heb 2 knoppen toegevoegd 
```html
<button class="prev">Previous</button>
<button class="next">Next</button>
```

in de javascript heb ik een eventlistener toegevoegd die luistert naar deze knoppen en houdt ik bij welke cel er actief is.

```javascript
document.querySelector('.prev').addEventListener('click', function(){
  selectedCell--;
  rotateCarousel();
})

document.querySelector('.next').addEventListener('click', function(){
  selectedCell++;
  rotateCarousel();
})
```

De functie die de carousel laat draaien, doet hetzelfde als we al in de css doen.
Hij berekend hoe de cellen gedraaid moeten zijn, en berekend de radius. vervolgens draait hij de carousel op basis van de waardes.

```javascript
function rotateCarousel(){
  let numberOfCells = document.querySelectorAll('.cell').length;
  let degreeStep = 360 / numberOfCells;
  let radius = Math.round( ( 220 / 2) / Math.tan( Math.PI / numberOfCells ));
 
  let angle = degreeStep * selectedCell * -1;
    carousel.style.transform = 'translateZ(' + -radius + 'px) ' + 
    'rotateY' + '(' + angle + 'deg)';
}
```

De laatste stap is om de gebruiker de mogelijkheid te geven om extra cellen toe te voegen.
ik heb van degrees, numberOfCells en radius een global variabel gemaakt (dit is niet best practise).

Ik heb een nieuwe functie genaamde changeCells. 
Deze functie kijkt hoeveel cellen er zijn en wat momenteel de waarde is van de slider.
De functie gaat vervolgens de graden, radius en de zichtbaarheid van de cellen weergeven.

```javascript
let selectedCell = 0;
let radius;
let degreeStep;
let numberOfCells;
const carousel = document.querySelector(".carousel");
let cells = carousel.querySelectorAll('.cell');
const slider = document.querySelector(".slider");

function rotateCarousel() {
  let angle = degreeStep * selectedCell * -1;
  carousel.style.transform =
    "translateZ(" + -radius + "px) " + "rotateY" + "(" + angle + "deg)";
}

function changeCells() {
  numberOfCells = slider.value;
  degreeStep = 360 / numberOfCells;
  radius = Math.round( (220 / 2) / Math.tan(Math.PI / numberOfCells));
  for (var i = 0; i < cells.length; i++) {
    var cell = cells[i];
    console.log(cell)
    if (i < numberOfCells) {
      // visible cell
      cell.style.opacity = 1;
      let cellAngle = degreeStep * i;
      cell.style.transform =
        "rotateY" + "(" + cellAngle + "deg) translateZ(" + radius + "px)";
    } else {
      // hidden cell
      cell.style.opacity = 0;
      cell.style.transform = "none";
    }
  }
    rotateCarousel();
}

document.querySelector(".prev").addEventListener("click", function () {
  selectedCell--;
  rotateCarousel();
});

document.querySelector(".next").addEventListener("click", function () {
  selectedCell++;
  rotateCarousel();
});

slider.addEventListener("change", changeCells);

changeCells();

```

![carousel in action](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/carousel.gif?raw=true)

Bekijk de [codepen](https://codepen.io/ramon96/pen/yLezzZK) om het eindresultaat te zien!
Speel met de perspective waarde om werkelijk te zien wat het nou precies doet.
Ik heb onwijs veel geleerd en het was me een leuk avontuur.

Behulpzame bronnen:

[Maken van een kubus](https://3dtransforms.desandro.com/cube)\
[Carousel uitleg](https://3dtransforms.desandro.com/carousel)\
[css tricks](https://css-tricks.com/almanac/properties/p/perspective/)\
[mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/perspective)

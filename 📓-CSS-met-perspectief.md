Tijdens de workshop van Sanne liet hij hoe je met perspectief diepte kon krijgen. 
Hij zei dat hij er niet al te diep op in ging, dus.... Dan kan ik er lekker onderzoek naar doen :)

## De Kubus
Een manier waarop ik iets het beste leer te begrijpen is door het gewoon te doen, dus ik zet meteen een [codepen](https://codepen.io/pen/) op waar ik lekker in kan klooien. 

Laat ik heel simpel beginnen door een kubus te maken. 

Een kubus heeft kanten.
Voorkant, zeikant achterkant bovekant etc.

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

Hier kon ik het al niet meer zelf uit me hoofd dus ben ik wat bronnen gaan raadplegen. 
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

Nu zet onze kubus er zo uit:

![begin kubus](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/beginning%20cube.png?raw=true)

Het lijkt net alsof er nog niks is gebeurd..
Dit komt omdat ze zeikanten zo recht staan dat ze haast onzichtbaar zijn.
maar als we de hoeken een diepte geven met translatez(100px), dan krijgen we al diepte te zien.

![kubus met translateZ](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/cube%20with%20translatez.png?raw=true)

Nu lijkt het me een goeie om eens met de waardes te spelen om te zien wat er gebeurd.
Ik merk dat als het waarde van de perspectief hoger zet, dat de kubus minder diep lijkt.
Als ik de waarde lager zeg, dan lijkt de kubus veel dieper te worden.

![minder perspectief](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/less%20perspective.png?raw=true)
![meer perspectief](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/more%20perspective.png?raw=true)

Ook de diepte moet kloppen.
Zet ik de waardes te hoog, dan vertrekken mijn zeikanten, zet ik ze te laag dan schuift alles in elkaar.

![meer translateZ](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/more%20translatez.png?raw=true)
![minder translateZ](https://github.com/Ramon96/weekly-nerd-1920/blob/master/docs/img/less%20translatez.png?raw=true)

Nu kunnen we met javascript de kubus naar een kant laten draaien.

Nu is het tijd voor wat javascript.

Eerst defineren we in de css hoe de kubus gedraaid moet zijn als die kant actief is. 

```css
.cube.show-front  { transform: translateZ(-100px) rotateY(   0deg); }
.cube.show-right  { transform: translateZ(-100px) rotateY( -90deg); }
.cube.show-back   { transform: translateZ(-100px) rotateY(-180deg); }
.cube.show-left   { transform: translateZ(-100px) rotateY(  90deg); }
.cube.show-top    { transform: translateZ(-100px) rotateX( -90deg); }
.cube.show-bottom { transform: translateZ(-100px) rotateX(  90deg); }
```

Vervolgens hebben we knoppen nodig waar we op kunnen drukken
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

ook willen we een transform transition op de kubus zetten, zodat hij smooth animeerd.

In de javascript doen we eigenlijk niet heel erg veel.
We kijken welke kant er `checked` is (standaard 1) en voegen aan de kubus de class. show-`value van de selected radio button`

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
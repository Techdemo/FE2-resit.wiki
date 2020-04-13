# Javascript core concepts

These are some of the core concepts discussed during the frontend development classes.

## Table of contents
* [Hoisting](#Hoisting)
* [Hoisting in eigen code](#Hoisting-in-eigen-code)
* [Scope](#Scope)
* [Scope in eigen code](#Scope-in-eigen-code)
* [Closures](#Closures)
* [Closures in eigen code](#Closures-in-eigen-code)
* [Closures](#Closures)
* [Closures in eigen code](#Closures-in-eigen-code)

- [X]4. [Context](#Scope)

- [X]1. Eigen code hoisting voorbeeld
- [X]2. Eigen code scope voorbeeld
- [ ]3. Eigen code closures voorbeeld
- [ ]4. Eigen code context voorbeeld

## Hoisting

Hoisting vindt plaats wanneer variabel declaraties of functie declaraties bovenaan hun desbetreffende scope worden geplaatst tijdens runtime. Het stelt een developer in staat om variabelen of functies te gebruiken, voordat deze worden verklaard.

Wat belangrijk om te weten is dat Javascript, tijdens runtime, alle declaraties van variabelen en functies, sowieso verplaatst naar de bovenkant van de scope waar ze in staan. 

```js
var a; // dit is de declaratie van een variabele
a = 100 // hier wordt de variabale geassigned

// oftwel in shorthand 
var a = 100
```

Wanneer we wat voorbeelden gaan bekijken wordt Hoisting vanzelf wat duidelijker. In het onderstaande voorbeeld zie je hoe een 'normale' situatie eruit zou zien. `var x` wordt bovenaan de global scope in shorthand gedeclareert en geassigned. De output van `console.log(x)` is vanzelfsprekend. 

```js
var x = 100
console.log(x)
// output is 100
```

Hoisting stelt ons in staat om de variabele `x` te gebruiken voordat we hem hebben geassigned. In het onderstaande voorbeeld maken we al gebruik van `x`, dat kan, wanneer we de variabele later in de code alsnog declaren. 

```js
x = 100;
console.log(x);
var x;
// output is 100
```

Waarom dit nog steeds werkt is dankzij hoisting. Javascript plaatst vanzelf `var x` naar de bovenkant van de code. Waardoor het dus zo uit gaat zien. 

```js
var x;
x = 100;
console.log(x);
// output is 100
```
Een ding om te onthouden is dat javascript alleen de declaratie hoist. Niet de initialisatie. De output van de onderstaande code zo daarom anders zijn.

```js
console.log(x)
var x = 100;
//output is undefined. 
```

de declaratie is er, maar op het moment dat console.log(x) runt, weet de code niet welke waarde `var x` heeft.

### Hoisting in eigen code

In mijn eigen code heb ik ook Hoisting toegepast. De code is [hier](https://github.com/Techdemo/FE2-resit/blob/master/public/js/index.js#L134) te vinden. 
Onderaan mijn Javascript document heb ik wat functies geschreven die ik hergebruik. Dit zijn functies die kleine handelingen verrichten op mijn DOM, maar geen grote ingrijpende invloed uitoefenen op mijn codebase. Vaak doe ik dit om de leesbaarheid van mijn code te verbeteren. 

Wat je ziet is dat de function call `loader();` of `sanitize()` eerder wordt geplaatst in het document. Oftewel, we declaren onze functie voordat de functies daadwerkelijke geassigned worden. Door Hoisting is het wel mogelijk om onze code op deze manier te schrijven. 

```js
// functions loader en sanitize worden in de bovenstaande code ook gecalled.

function loader() {
  //sanitize kunnen we hier callen 
  sanitize()
  const markup =
    `<div class="loader">Loading..</div>`
  cardList.insertAdjacentHTML("afterbegin", markup)
}
//sanitize wordt hier pas geassigned. Door hoisting kunnen we dit zo schrijven. 
function sanitize(){
  cardList.innerHTML = ''
}
```

## Scope

De scope is de huidige context waarin code wordt uitgevoerd. Dit houdt in dat waardes en expressions te benaderen zijn of kunnen worden gereferenced binnen dezelfde context als waarbinnen zij worden uitgevoerd. door de scope wordt dus bepaald of deze waardes uberhaupt te benaderen zijn. Als waardes niet binnen de scope vallen zijn ze ook niet te benaderen. 

Er zijn drie soorten scope De global scope, block scope en de local scope. Het soort scope bepaald dus of, waar en hoe bepaalde waardes toegankelijk zijn. 
De global scope betekend dat de variabele toegankelijk is over het gehele script en window. Function scope is beperkt tot de binnenkant van de functie waar de variabele wordt gedeclared. Maar ook zogenaamde child scopes zoals functions die genest zijn. Variabelen in de function scope zijn niet toegankelijk buiten de functie waarin ze gedeclared worden. 
Block level scope wordt nog verder gelimiteerd tot de statement of expression waarin de variabele wordt gedeclared. Of nog simpelere gezegd; tussen de open `{` en sluitende `}`. 

Hieronder een voorbeeld van een global scope. De global scope stelt een variabele beschikbaar tot de gehele window. Oftewel, de variabele is toegankelijk vanuit het gehele stuk code. Vaak worden deze variabelen bovenaan het document gedeclareerd en worden niet omringd met brackets. 

```js
// var num bevindt zich in de global scope
var num = 5

function showNum(){
// de global scope maakt var num beschikbaar, zelfs in de functie.
   return num;
}

console.log(showNum())
//output is 5
```

De local scope is iets anders. Als we de variabele `var num` verplaatsen naar de function body van `function showNum` en de volgende code block uitvoeren, geeft het ons een andere output. 

```js
function showNum(){
 var num = 5
 return num;
}

console.log(num);
// output is ReferenceError: num is not defined

```
Je ziet dat `var num` een error teruggeeft. Dat komt omdat we de variabele hebben verplaatst naar de function body. Daarmee valt de variabele niet meer in de global scope maar in de local scope van `function showNum`.
Wanneer `var num` in de global scope zou staan, had onze `console.log(num)` een geldige output gegeven en geen error. Hoe kunnen we dit aanpassen? 

```js
function showNum(){
 var num = 5
 return num; 
}

console.log(showNum())
// output is 5
```

We loggen nu de uitkomst van de functie in plaats van de variabele zelf. Dit kan omdat de functie wel toegang heeft tot de variabele die in zijn eigen local scope staat. Dus kan de functie de variabele teruggeven wanneer we de functie aanroepen.

Wil je scope toepassen in je eigen code kan ik aanraden om ook het verschil tussen _var_, _let_ & _const_ te kennen. Een _Var_ kan in zowel de global scope of de function scope worden geplaatst, maar zal je nooit een block level scope bieden. Dit is waar _Let_ zijn intreden doet. Wanneer je een variabele aanduidt met `let num = 5` ipv `var num = 5`, geef je `num` een block level scope. De variabele is dus alleen toegankelijk binnen zijn eigen statement waarin de variabele gedeclared wordt. 
_const_ heeft net als _let_ een eigen block scope, echter komt _const_ met 2 speciale karakter eigenschap.
_const_ is bedoeld voor variabelen die als constante kunnen worden beschouwd. Wanneer een variabele met const wordt gedeclared kan hij niet meer gereassigned worden. Dit geeft de variabele een soort laag van bescherming. Echter, is het belangrijk om te beseffen dat de waardes van Const wel kunnen worden aangepast. Dit is met name het geval wanneer Const als een object aanduiding wordt gebruikt. 

```js
const bird = {
 name: 'Pigeon', 
 color: 'white'
}; 

bird = {
 name: 'Parrot'
 color: 'yellow'
}

//output is 
Uncaught TypeError: Assignment to constant variable.
Object{name: 'Pigeon',  color: 'white'}
Object{name: 'Parrot', color: 'yellow'}

// dit komt omdat de keys van een object niet beschermd worden door het gebruik van const
``` 

### Scope in eigen code 
In mijn [code](https://github.com/Techdemo/FE2-resit/blob/master/public/js/index.js#L2) heb ik `const cardList` in de global scope geplaatst. Aangezien dit een variabele is die ik vaak gebruik in de rest van mijn code besloot ik deze in de global scope te plaatsen. Zo heeft iedere functie in mijn code toegang tot deze variabele. Het is natuurlijk niet echt aan te raden om een variabele in de global scope te plaatsen. Hoewel het in deze simpele codebase prima kan, is het in de praktijk niet aan te raden om variabelen in de global scope te plaatsen.
- Je kan de naam van de variabele niet meer gebruiken in de rest van je codebase. 
- Wanneer je variabele in de global scope plaatst, zal deze variabele resources van je browser blijven gebruiken zolang de browser gebruik maakt van de website. De variabele bestaat namelijk altijd. In tegenstelling tot variabelen die zich in de local scope  van een functie bevinden. Deze variabele bestaan alleen zolang de functie op de stack ligt.

Variabelen in de global scope zijn ook vatbaar voor onbedoelde veranderingen van hun waardes. Om dit probleem in te dekken heb ik besloten om geen `var` te gebruiken maar `const`. 

Verder maak ik gebruik van de block scope die `const` met zich meebrengt. Daardoor kan ik de naam _markup_ meerdere keren gebruiken in [mijn script](https://github.com/Techdemo/FE2-resit/blob/master/public/js/index.js#L32). Bij het fetchen van een api gebruik ik `let data` om mijn response mee aan te duiden. De naam `data` is een persoonlijke conventie geworden om responses van api's mee aan te duiden. Doordat ik `let` gebruik binnen de function scope kan ik data meerdere keren gebruiken in mijn document.  



## Closures

Wanneer code in Javascript wordt uitgevoerd, is de omgeving waarin specifieke stukken code worden uitgevoerd zeer belangrijk. Zoals al eerder besproken hebben we de Scope tot onze beschikking om te bepalen in welke omgeving code wordt uitgevoerd. 
Een closure is een functie binnen in een functie, maar die wel toegang heeft tot zijn omringende variabelen. Met omringende variabelen bedoel ik de variabelen en parameters binnen de parent-function.

Als we kijken naar een function genest in een function, een parent en een child bij wijze van spreke. De child function heeft toegang tot zijn eigen variabelen binnen zijn eigen scope. Maar, deze child function heeft ook toegang tot alle variabelen die in de scope van zijn parent staan. 
Dus variabelen gedefineerd tussen de brackets van de child alswel tussen de brackets van de parent. Wanneer

Je kan heel simpel zelf een closure opzetten door een functie toe te voegen binnen in een andere functie. 
```js
var withTitle = "with songtitle: "

function showSong(artist, song) {
var nameArtist = "Artist name is ";
 function makeFullTitle() {
 return nameArtist + artist + withTitle + song;
}
return makeFullTitle();
}

showSong("Micheal Jacksong", "Billie Jean");
``` 

De binnenste functie heeft niet alleen toegang tot de omringende variabelen maar ook tot de parameters. In het bovenstaande voorbeeld behoort `var nameArtist` tot de lexical scope van `function makeFullTitle`. Dan is er nog de global scope waar `var withTitle` zich in bevindt.

Een nog beter voorbeeld

```js
function startUpTimer(){
 let timer1 = document.getElementById('timer1');
 let timer2 = document.getElementById('timer2');

 createTimer(timer1, 500)
 createTimer(timer2, 750)
}

function createTimer(id, time){
 var counter = 0;
 setInterval(timeIt, time)
 function timeIt(){
  id.innerHTML(counter);
  counter++
 }
}

startUpTimer()
```
In het bovenstaande voorbeeld zorgt `startUpTimer()` er voor dat er twee timers in de DOM beginnen met het optellen van een counter variabelen. De functie `createTimer()` wordt namelijk twee keer gecalled. Je zou verwachten dat dit niet kan, twee dezelfde dom elementen die apart en zelfstandig van elkaar optellen met een setInterval. Met behulp van Closure is dit dus wel mogelijk. Elke `CreateTimer(id, time)` heeft zijn eigen parameters die toegankelijk zijn voor `timeIt()`. Maar alleen toegankelijk binnen zijn eigen createTimer() functie. Door closure blijft `var counter = 0;` alleen beschikbaar binnen de scope van createTimer() en bevindt zich in de lexical scope van `timeIt()`. 

### Closure in mijn eigen code
In mijn code heb ik een andere vorm van een closure gevonden. De `forEach()` method maakt ook eigen closures per array element. Dat is [hier](https://github.com/Techdemo/FE2-resit/blob/master/public/js/index.js#L107) te zien. 
Per `entry` element wordt er een functie uitgevoerd die we meegeven in de `forEach()`. Binnen deze function scope worden er methods uitgevoerd specifiek aan de entry waarover gelooped wordt. Ten slotte heeft `unobserve()` toegang tot de lexical scope van de forEach(), de intersection observer api. 


## Context
Context is wellicht een van de meest abstracte begrippen in dit lijstje van 'core javascript concepten'. 
Objecten en Methods beslaan een enorm groot deel van waar Javascript uit bestaat. Om context te begrijpen is het belangrijk om dit in te zien. Wanneer een functie een onderdeel is van een object, noemen we die functie een method. Een method valt binnen de context van het desbetreffende object. Wanneer een functie geen onderdeel is van een object, noemen we dat een regular function. Maar dan nog is deze function onderdeel van het Window Object.  

Context refereert dus naar het object waar de functie tot behoort. Wanneer je het over Context hebt, heb je tevens vaak over het keyword "This". Iedere functie heeft tijdens de uitvoering van de functie, een referentie naar zijn huidige 'execution context'. "This" is een referentie naar het object waar de method/function onder valt. 

Met wat voorbeelden wordt het concept duidelijker. 

```js
// methods in objecten
const movie = {
 title: "Braveheart",
 play() {
  console.log(this);
 }
};

movie.play();
//output is {title: "Braveheart", play: f}
```
In het bovenstaande voorbeeld refereert This naar het movie object. De functie waarin `This` gelogged wordt is een method van het object `const movie`. De context refereert in dit geval naar `const movie`. 
Wanneer je als developer leert om Context in je eigen voordeel in te zetten, kun je code schrijven die veel leesbaarder is. Regular functions en het 'new' keyword kunnen ons hierbij helpen. 

```js 
function movie(){
 console.log(this)
}

movie();
// output is het Window object
```
In het bovenstaande voorbeeld zie je hoe een regular function niet meer binnen de context van het Movie object valt. De functie staat in de global scope en wanneer we This loggen is de output dan ook het Window object van de browser. 
Met de 'new' keyword kunnen we efficient een nieuw object aanmaken en This toepassen binnen een constructor functie om het object properties toe te wijzen die we als parameters.

```js
// conventie verteld ons dat constructor functies met een hoofdletter worden geschreven
function Movie(title){
 this.title = title
 console.log(this)
}

const m = new Movie('Braveheart') 
//output is Video {title: "Braveheart"}
```
Het gebruik van `new` geeft ons een nieuw leeg object. function Movie is een constructor functie en door This in deze constructor te zetten, refereren we naar het nieuwe leeg Movie object. Met `this.title = title` voegen we de property `title` toe aan het nieuw lege Movie object. De constructor functie opereert nu binnen de context van het nieuwe Movie object. 
Waarom is dit vet? In dit voorbeeld gaat het om 1 film. Maar wat nou als er 1000 films zijn waarbij we voor elke film een nieuw object moeten aanmaken. Dan kunnen we voor elke film `new Movie()` schrijven, met daarin de benodigde parameters. function Movie geeft ons dan netjes een film object terug. 
Tevens kunnen we het slim toepassen van Context nog verder door trekken door een Inheritance tree op te stellen.

### Context in mijn eigen code. 
In de eerste instantie had ik een beetje moeite om Context te herkennen en toe te passen in mijn eigen code. Maar ik besloot om dit toe te passen in het renderen van mijn Mealcards. Voor elke maaltijd die ik wel in de DOM wil plaatsen na het fetchen van de api, maak ik een nieuw leeg object aan. [Hiervoor](https://github.com/Techdemo/FE2-resit/blob/master/public/js/index.js#L73) gebruik ik het keyword 'New'. 

Voor dit object heb ik een method genaamd `Meal`. Met behulp van destructering haal ik alle properties die ik wil gebruiken uit het originele response meal object. Binnen zijn execution context wordt er markup opgesteld. [hier](https://github.com/Techdemo/FE2-resit/blob/master/public/js/index.js#L129) 

Daarna, voeg ik een constructor functie toe aan het Meal object die er voor moet zorgen dat de markup daadwerkelijk aan de DOM wordt toegevoegd genaamd `render()`. Wellicht is dit niet de meest elegante manier om dit op deze manier op te lossen. Echter, ik vond het wel heel interessant om door middel van deze code uit te vinden wat `This` nou precies doet. Ook heb ik nu een veel beter idee van hoe je keywords kan gebruiken om leesbaardere code te schrijven. 



 
# Javascript core concepts

These are some of the core concepts discussed during the frontend development classes.

## Table of contents
- [ ]1. [Prototypes](#Prototypes) 
- [ ]2. [Hoisting](#Hoisting)
- [ ]3. [Asynchronous programming](#Asynchronous-programming)
- [ ]4. [Scope](#closures)
- [ ]5. [Closures](#Context) 
- [ ]6. [Context](#Scope)

## Prototypes
## Hoisting
## Asynchronous programming
## Scope
## Closures

Closures laat javascript developers code schrijven die beknopter is maar tevens ook netter om te lezen. Closures zijn een vaak voorkomende fenomeen in een codebase, ook al heeft de developer dit zelf niet door. 

Een closure is een functie binnen in een functie, maar die wel toegang heeft tot de omringende functie variabelen. Een closure heeft drie verschillende niveau's hierin, ook wel genoemd de scope chain. De closure heeft toegang tot zijn eigen scope. Dus variabelen gedefineerd tussen zijn eigen brackets. Het heeft ook toegang tot de omringende variabelen (lexical scope) en het heeft toegang tot de global scope.

Je kan heel simpel zelf een closure opzetten door een functie toe te voegen binnen in een andere functie. 
```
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

## Context
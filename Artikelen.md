# TypeScript

### Wat is het? 

TypeScript is een superset van JavaScript, wat betekent dat het alle functionaliteit van JavaScript bevat en er extra lagen aan toevoegt. TypeScript biedt de gebruiker meer controle over zijn code in de vorm van typeannotaties, interfaces en klassen.

Sommige talen laten programma's met fouten helemaal niet toe. Fouten in code detecteren zonder deze uit te voeren, wordt statische controle genoemd . Bepalen wat een fout is en wat niet is gebaseerd op het soort waarden waarop wordt gewerkt. Dit staat bekend als statische typecontrole.

### Hoe gebruik je het?

TypeScript controleert een programma op fouten voordat het wordt uitgevoerd en doet dit op basis van het soort waarden. 
Het is een statische typecontrole. Hier onder is een voorbeeld van een fout die TypeScript zal vinden. 

Hier een spel fout in Heigth
```
const obj = { width: 10, height: 15 };
const area = obj.width * obj.heigth;
```
En hier het antwoord van TypeScript
```
const obj = { width: 10, height: 15 };
const area = obj.width * obj.heigth;

Property 'heigth' does not exist on type '{ width: number; height: number; }'. Did you mean 'height'?
```

Het laat ook andere fouten zien zoals:

```
let a = (4
')' expected
```

In TypeScript kan je variabelen ook een vaste waarde geven zodat er niet iets anders gebruikt kan worden.

```
Var naam:string = 'Sietse'
const hobbies:string[] = ['gamen', 'muziek', 'Lezen']

```
Dit is super handig in teamverband. Al werk je met ze 6e in hetzelfde verband is het bijna logisch dat je je variabelen soms verkeerd krijgt. Nu hoef je alleen je muis erop te houden en het zal je precies laten zien wat TypeScript verwacht. Of al maak je wel een fout krijg je gelijk in je editor al te zien wat je fout hebt gedaan. 

Ik hoop in mijn stage ook met TypeScript te werken want dit is volgens mij heel handig al heb je het onder de knie

# Screenreaders

### Wat is een screenreader

Een screenreader werkt door de informatie die op het scherm staat om te zetten naar spraak met een computergestuurde stem. Het gebruik kan ook gecombineerd worden met een brailleleesregel, zodat de gebruiker de tekst kan lezen. Hierbij leest de screenreader niet alleen lopende tekst, maar ook de tekst in bijvoorbeeld knoppen, links en menu's. Hierdoor wordt het mogelijk om alle functionaliteit van de computer te ontsluiten als de maker hierop bedacht is. Het is goed om te beseffen dat het gebruik van een screenreader in het begin vaak als overweldigend en intensief wordt ervaren. Vooral de ogenschijnlijke stortvloed aan woorden zijn we niet gewend te verwerken, maar ook op het gebied van bediening komt er veel op je af.

Daarom als developer moet je het zo gemakkelijk mogelijk maken.

### Wat kan je doen?

Als eerste moet je zorgen dat je HTML goed is opgebouwd en semantisch correct. Dit geeft logische structuur waar een screenreader veel aan heeft. Verder is het handig om een skiplink toe te voegen. Een skiplink is een onzichtbare link bovenaan de DOM die de gebruiker direct naar de belangrijke content zal verplaatsen. Dit is super handig al heb je terugkerende gebruikers zodat ze niet de heletijd door de navigatie heen moeten tabben. 

Dat is het volgende punt. Veel mensen gebruiken de tab knop om je pagina te navigeren. Test dit en zorg dat je hele website werkt hiermee. Ook moet je testen dat alles werkt doormiddel van de enter knop. Het kan zijn dat bepaalde functies niet goed reageren op de tab knop. Ook sommige pop up boxes kan de screenreader niet lezen en daar zou de gebruiker nooit uit kunnen komen.

Koppen, landmarks, links en zoeken binnen een pagina behoren tot de meest gebruikte methoden om snel inhoud te vinden.

De drie belangrijkste stukjes informatie zijn:

* Naam: Dit kan een zichtbare tekst zijn zoals een label in een knop, maar het kan ook onzichtbaar gekoppeld zijn als er bijvoorbeeld een icoontje gebruikt wordt.
* Rol: Met welk type element hebben we te maken? Bijvoorbeeld een knop, afbeelding, menu of het venster van een programma.
* Waarde: De status van het element. Is het actief, geselecteerd of juist uitgeschakeld.

### Hoe test ik het?

Dat is heel simpel. Windows heeft een ingebouwde screenreader genaamd verteller. Al zet je het aan krijg je een menu die exact uitlegt wat het kan en de verschillende key commands. Apple heeft ook zoiets in het toegankelijkheid menu. Maar er zijn uiteraard ook andere opties. Ik heb een project afgelegd met een slecht ziende vrouw en zei gebruikte JAWS. JAWS is wel heel duur dus dat kan soms wat moeilijk zijn om mee te testen.

# Css counters

### Wat is het?

Met CSS-tellers kan je het uiterlijk van de inhoud aanpassen op basis van de locatie in een document. U kunt tellers bijvoorbeeld gebruiken om de kopjes in een webpagina automatisch te nummeren, of om de nummering op geordende lijsten te wijzigen. Tellers zijn eigenlijk variabelen die worden onderhouden door CSS waarvan de waarden kunnen worden verhoogd of verlaagd door CSS-regels die bijhouden hoe vaak ze worden gebruikt. U kunt uw eigen benoemde tellers definiëren en u kunt ook de list-itemteller manipuleren die standaard wordt gemaakt voor alle geordende lijsten.

### Hoe gebruik je het?

Om een ​​teller te gebruiken moet deze eerst worden geïnitialiseerd op een waarde met de counter-reset eigenschap. De waarde van de teller kan dan worden verhoogd of verlaagd met behulp van de counter-increment eigenschap. De huidige waarde van een teller wordt weergegeven met de functie counter() of counters(), meestal binnen een eigenschap van een pseudo-element content property. Het verschil tussen counter() en counters() is dat de counters() functie wordt gebruikt wanneer de telling voor geneste niveaus de telling van bovenliggende niveaus moet bevatten.

Hieronder zetten we een teller met de naam section van de standaardwaarde (0)

```
counter-reset: section;
```

Je kan ook meerdere tellers initialiseren, waarbij je optioneel voor elk een beginwaarde kunt opgeven. Hieronder initialiseren we de secties topic tellers naar de standaardwaarde, en de pageteller naar 3.

```
counter-reset: section page 3 topic;
```

Eenmaal geïnitialiseerd, kan de waarde van een teller worden verhoogd of verlaagd met counter-increment. De volgende declaratie zou bijvoorbeeld de section teller op elke h3 tag met één verhogen.

```
h3::before {
  counter-increment: section;
}
```
De waarde van een teller kan worden weergegeven met de functie counter() of counters() in een content eigenschap.

```
h3::before {
  counter-increment: section;                 /* Increment the value of section counter by 1 */
  content: "Section " counter(section) ": ";  /* Display counter value in default style (decimal) */
}
```

Het resultaat hiervan is:
```
1 One
  1 Nested one
  2 Nested two
2 Two
  1 Nested one
  2 Nested two
  3 Nested three
3 Three
```

## Bronnen

Gavin Ligthart -Label A

Nils Binder -9elements

Leonie Watson

Simons, B. (2019, 27 juni). Testen met een screenreader. AnySurfer. Geraadpleegd op 19 juni 2022, van https://www.anysurfer.be/nl/documentatie/artikels/detail/testen-met-een-screenreader

Alles over screenreaders. (2021, 23 augustus). Welkom bij Toegankelijk Online. Geraadpleegd op 19 juni 2022, van https://toegankelijkonline.nl/artikelen/alles-over-screenreaders#:%7E:text=Een%20screenreader%20werkt%2C%20door%20de,gebruiker%20de%20tekst%20kan%20lezen.

Wikipedia contributors. (2022, 28 mei). TypeScript. Wikipedia. Geraadpleegd op 19 juni 2022, van https://en.wikipedia.org/wiki/TypeScript

JavaScript With Syntax For Types. (z.d.). Typescript. Geraadpleegd op 19 juni 2022, van https://www.typescriptlang.org/

CSS Counters. (z.d.). W3schools. Geraadpleegd op 19 juni 2022, van https://www.w3schools.com/css/css_counters.asp

Using CSS counters - CSS: Cascading Style Sheets | MDN. (2022, 10 juni). Mozilla. Geraadpleegd op 19 juni 2022, van https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Counter_Styles/Using_CSS_counters


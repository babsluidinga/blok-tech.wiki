# Hoofdstuk 15, 18 samenvattingen
Babs Luidinga - TECH 1 10-02-2021

## Hoofdstuk 15
### Handling events
Een van de technieken die gebruik wordt om de in- en uitvoer te verzorgen is Polling. De hardware, of het besturingssysteem kan via deze manier toetsaanslagen of muisklikken opmerken en deze in een wachtrij plaatsen. Een programma kan dan periodiek de wachtrij controleren en reageert vervolgens op events die daar nieuw aan zijn toegevoegd. Het is het best om code pas te activeren op het moment dat de gebeurtenis ook werkelijk plaats vind. Dit kan bijvoorbeeld door een functie te registreren als 'handler'

``` js
 window.addEventListener("click", () => {
    console.log("You knocked?");
  });
```
Door een addEventListener methode aan te roepen op de window, wordt het tweede argument geregistreerd dat moet worden aangeroepen wanneer het eerste argument (de gebeurtenis die beschreven wordt) zich voordoet. Naast het feit dat je dus een handler op de window kan zetten, kan je dit ook op een node zetten. 

``` js
  button.addEventListener("click", () => {
    console.log("Button clicked.");
  });
```
Je kan ook via HTML een handler toevoegen, dit doe je door een onlick attribuut aan de node te geven. 

Hoe specifieker het element waar je een event handler aan hangt, hoe eerder hij ernaar luistert. Een voorbeeld hiervan is dat als je in een paragraph een button zet en er allebei een eventlistener aan hangt, zal hij altijd eerst luisteren naar wat de button zegt en daarna pas naar wat de paragraph zegt. 

Wil je dit voorkomen? Dan kan je de gebeurtenis handler `stopPropagationmethod` op het event object aanroepen. 

## Hoofdstuk 18
### HTTP and forms

Op het moment dat je een URL intypt in de browser, de browser gaat als eerst op zoek naar het adres van de server die bij deze URL hoort. Vervolgens zal het proberen im een TCP connectie te maken op port 80, dit is de standaard port voor HTTP verkeer. Als de server bestaat en de verbinding wordt gemaakt krijgt je vervolgens de response 200 terug. Dit betekend dat het is gelukt om een verbinding op te zetten en wordt je geleid naar de pagina. Naast deze 200 code heb je nog heel veel andere codes die je kan krijgen. De meeste die je te zien zal krijgen zijn codes die beginnen met een 4, of 5. 

Als de foutcode begint met een 4, dan betekent dit dat er iets fout is gegaan bij het aanvragen (de request) van de pagina

Als de foutcode begint met een 5, dan betekent dit dat er iets fout is gegaan bij de kant van de server. Hierbij kan je bijvoorbeeld denken aan een error, of een stroomstoring van de server. 

Als je een formulier op een website wilt versturen, maakt de browser automatisch een request aan bij de URL. Een voorbeeld hiervan is: 

```
GET /example/message.html?name=Jean&message=Yes%3F HTTP / 1.1
```
* `?` staat aan het eind van het bronpad
* hierna volgen `names` en `values` van het formulier
* `&` Staat tussen verschillende inputs in, als je dus meerdere gegevens heb moeten invullen
* `%3F` staat voor een `?`, het is een ongeschreven regel dat elk formaat zijn eigen manier nodig heeft om aan karakters te ontsnappen (URL encoding)

Het veilige HTTP-protocol, dat wordt gebruikt voor URL's die beginnen met https: // , omhult HTTP-verkeer op een manier die het moeilijker maakt om te lezen en ermee te knoeien.

## Brongebruik

Haverbeke, M. (2018). Eloquent Javascript, 3rd Edition (3de editie). Amsterdam University Press.

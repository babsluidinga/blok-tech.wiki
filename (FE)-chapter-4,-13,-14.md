# Hoofdstuk 4, 13, 14 samenvattingen
Babs Luidinga - TECH 1
10-02-2021
## Hoofdstuk 4
Javascript en datastructuren zijn opgebouwd uit zogeheten 'atomen'. Voorbeelden hiervan zijn: numbers, booleans en strings. Objects zorgen ervoor dat je waarden en andere objects kan groeperen om completere data structuren te maken. 

Als je een reeks van waarden wilt opslaan in Javascript, doe je dit in een array. Deze waarden hoeven echter niet van hetzelfde datatype te zijn, zo kan je een number, boolean en string gewoon in dezelfde array zetten, mocht dit nodig zijn (Duckett, 2014.) Wat belangrijk is bij een array, is dat hij begint met het tellen van waarden bij 0. De eerste waarde zal dus het nummer 0 in de array zijn en niet het nummer 1, zoals je eigenlijk zou denken. 

Bijna alle Javascript waarden hebben properties, je roept deze aan op 2 manieren: 

`Value.X` - dot methode
`Value[X]` - brackets methode

geen van deze manieren is fout of goed, wel kan je bij de Brackets methode ook een variabele als property neerzetten, wat het wellicht in sommige situaties handiger maakt (Haverbeke, 2018). Wat je ook kan doen is een functie als property neerzetten, dit noem je ook wel een method. 

Javascript bevat ook objects, dit is eigenlijk een soort verzameling van verschillende properties. Dit kan je zien als verschillende eigenschappen van het geheel, denk hierbij bijvoorbeeld aan een auto. Een auto heeft bijvoorbeeld de eigenschappen: kleur, materiaal, gewicht, energielabel, aantal PK's en ga zo maar door. 

## Hoofdstuk 13
HTTP (Hyper Text Transfer Protocol) is een protocol voor het ophalen van informatie, denk hierbij aan html files of afbeeldingen. Het World Wide Web (WWW) is eigenlijk een reeks van deze protocollen, die er vervolgend boor zorgt dat er iets te zien is in de browse. Elk document op het web krijgt een unieke 'naam', namelijk de URL (Uniform Resource Locator). Een URL bestaan uit een protocol (HTTP of HTTPS), een server én een path.

HTML (Hyper Text Markup Language) wordt gebruikt om webpagina's mee op te stellen. HTML documenten bestaan uit een head en een body, de head is niet zichtbaar voor de gebruiker, je kan hier echter wel belangrijke informatie vinden, zoals de titel van een pagina, welke files aan de pagina gekoppeld staan, zoals bijvoorbeeld een stylesheet en eventuele fonts die geladen moeten worden voordat de pagina te zien is. De body daarentegen is wel zichtbaar in de browser van de gebruiker. Hier staat dus alles in wat je aan een gebruiker mee wilt geven, de afbeeldingen die hij te zien moet krijgen en de titels en tekst die hij kan lezen zijn hier voorbeelden van. 

Javascript zorgt ervoor dat jouw statische HTML pagina dynamisch wordt, zodat de gebruiker interactie met jouw pagina kan hebben (Duckett, 2014). 

## Hoofdstuk 14
Op het moment dat je een webpagina opent, 'tekent' html de pagina op het scherm. Hij geeft de tags die jij in de html hebt geschreven vorm, zodat het er goed leesbaar uit komt te zien voor de gebruiker (Haverbeke, 2018). Tags zijn dingen als 

`<h1> Hello world ;) </h1>`  

Zoals je hierboven ziet hebben veel tags zowel een opening als sluiting nodig, tussen de opening en de sluiting zet je vervolgens de content neer die de gebruiker te zien krijgt. In dit geval komt het er dus zo uit te zien: 

# Hello World ;) 

Een tree is opgebouwd uit verschillende nodes, deze nodes kunnen vervolgens Weer refereren naar andere nodes en zo kan dit in theorie oneindig doorgaan. Dit concept noem je nesting (Haverbeke, 2018). Elke datastructuur die in een tree wordt genoemd, heeft een root. In het document Object Model (DOM) is dit bijvoorbeeld de root: 

`document.documentElement`

Tags in de dom kan je door middel van Javascript vinden en vervolgens manipuleren. Zo kan je bijvoorbeeld een class aan de tag toevoegen, of juist verwijderen, zodat je vervolgens door middel van CSS de opmaak aan kan passen (Duckett, 2014).  

## Brongebruik

Duckett, J. (2014). JavaScript and JQuery: Interactive Front-End Web Development (1ste editie). Wiley.

Haverbeke, M. (2018). Eloquent Javascript, 3rd Edition (3de editie). Amsterdam University Press.

# Progressive enhancement 

In dit onderzoek zal ik gaan onderzoeken wat progressive enhancement inhoud en hierbij wat voorbeelden gebruiken. Daarnaast zal ik ideeën genereren die ik wellicht voor mijn eigen applicatie kan gebruiken en toepassen. 

Progressive enhancement is simpel gezegd een principe binnen webontwikkeling. Het zorgt ervoor dat de user experience wordt verbeterd in hoeverre het device het aan kan. De website of applicatie krijgen bepaalde functies mee maar als het device dat niet ondersteund dan is het nog steeds mogelijk om de website of applicatie te gebruiken. Om progressive enhancement toe te passen is het dus belangrijk dat je begint met een basis en dus hierbij rekening houdt dat elke device dit zou kunnen gebruiken. Als de basis goed te gebruiken is kan er worden gekeken naar wat er toegepast kan worden om zo je website of applicatie te verbeteren. 

Om een beter beeld te creëren van wat het nou is zal ik wat voorbeelden geven die websites gebruiken als progressive enhancement:

**Web Fonts**

Bij het designen van een website zijn web fonts onmisbaar. Het is cruciaal om een goed font te gebruiken om zo de experience van je gebruikers zo fijn mogelijk te maken. Browers hebben een eigen default fonts die toegepast zullen worden aan jouw teksten als er verder geen ander font is toegewezen. Wanneer er meerdere soorten fonts worden toegepast aan de teksten dan praten we over progressive enhancement. Dus wanneer het voor het device niet mogelijk is om deze aangewezen fonts te gebruiken worden de default fonts gebruikt. Hierdoor zal de tekst altijd een font hebben waardoor de gebruiker altijd de tekst kan lezen. 

**Responsive webdesign**

Door de opkomst van telefoons en steeds kleinere schermen moest er gekeken worden naar een manier om de websites of applicatie zo te designen zodat het naast de computer ook te gebruiken was op de telefoon. Door het toepassen van responsive design werd het mogelijk om dezelfde functionaliteiten te behouden wanneer er een telefoon wordt gebruikt. In de CSS kan je de minimale en maximale grote van een scherm mee geven. Zodra het scherm aan deze afmetingen voldoet zal het aangepaste design toepast worden. 


**JavaScript**

Alle functies die met JavaScript worden gemaakt is een vorm van progressive enhancement. Denk hierbij aan een class toevoegen aan een element wanneer er een functie wordt uitgevoerd of HTML-elementen manipuleren. 


Voor mijn eigen feature wil ik op alle vlakken, dus HTML, CSS en JavaScript, iets van progressive enhancement toevoegen. Bij mijn HTML-code heb bij de namen al de attribute: required toepast. Dit zorgt ervoor dat deze velden ingevuld moeten zijn om het formulier op te kunnen sturen. Als de gebruiker het formulier zonder naam op probeert te sturen zal het als response een rode lijn om de oningevulde input boxes zetten en een tekst laten zien dat deze box ingevuld moet worden om het op te kunnen sturen. Daarnaast heb ik verschillende placeholders geplaatst zodat de gebruiker een idee heeft van wat ze moeten invullen. 

Voor mijn CSS wil ik meerdere fonts toepassen zodat de default font niet wordt gebruikt voor de teksten in mijn code. Verder wil ik mijn applicatie responsive maken zodat het op telefoon en tablet te gebruiken is. 

In mijn HTML heb ik een checkbox staan om daarmee akkoord te gaan met de algemene voorwaarden. Met JavaScript wil ik ervoor zorgen dat deze aangevinkt moet zijn om het formulier te kunnen sturen. Daarnaast wil ik goede feedback teruggeven als het niet aangevinkt is. 

## Mijn eigen uitwerking 

**Web fonts en responsiveness**

Wat ik hier boven in my onderzoek al hebt benoemd is dat het gebruik van backup fonts en het maken van een responsive design een vorm is van PE. Dit heb ik dus uiteraard ook toegepast op mijn eigen code. 

<img src="https://github.com/annekesteller/bloktech/blob/main/static/images/font%20voorbeeld.png" width=600px>

Je kan hier zien dat ik meerdere fonts heb gebruikt. Er wordt uiteraard altijd een default font laten zien maar met dit stukje code heb ik de stylinng voor vele apparaten kunnen verbeteren doormiddel van het gebruik van een bijpassende font. Als deze font niet gedownload kan worden dan zal de browser de eerst volgende font gebruiken. 

<img src="https://github.com/annekesteller/bloktech/blob/main/static/images/responsiveness.png" width=400px> 


Doormiddel van responsive code heb ik ervoor gezorgd dat mijn applicatie ook gebruikt kan worden voor telefoon gebruikers. Dit verbeterd de gebruiksvriendelijkheid en zorgt ervoor dat er geen complete andere code geschreven moet worden om de applicatie te kunnen gebruiken.


**JavaScript** 

Voor mijn client-side JavaScript heb ik ervoor gezorgd dat je de algemene voorwaarden button heb moeten aangevinkt om het formulier te kunnen versturen. Dit kan je natuurlijk al met HTML doen met de attribute required maar met JavaScript heb ik deze ervaring wat verbeterd.

<img src="https://github.com/annekesteller/bloktech/blob/main/static/images/required.png" width = 700px> 

<img src="https://github.com/annekesteller/bloktech/blob/main/static/images/formulier%20.png" width = 700px>
 

Als de checkbox niet is aangevinkt dan krijgt de gebruiker feedback terug dat ze het moet hebben aangevinkt om door te kunnen gaan. Dit gedaan doormiddel van het toevoegen van een classlist en een if/else statement. Ik heb als eerst de required attribute die ik in de HTMl heb gezet weggehaald anders zal de code het niet doen. Als de checkbox is aangevinkt zal de user doorgestuurd worden naar de account pagina. In elk ander geval dus in deze situatie als het niet is aangevinkt, zal de gebruiker feedback op het scherm zien zodat hij weet dat het aanvinken van de algemene voorwaarden verplicht is. 










Bronnen:

https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
https://onlinemarketingagency.nl/marketingtermen/progressive-enhancement/


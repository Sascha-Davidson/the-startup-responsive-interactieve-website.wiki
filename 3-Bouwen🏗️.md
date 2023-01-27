## het begin<br>
Deze opdracht vraagt van ons dat we een responsive website maken zo ik ben met al mijn ontwerpen mobile first begonnen.

### idee 1
[Zie idee 1](https://sascha-davidson.github.io/the-startup-responsive-interactieve-website/mobile-first-demo/index.html)

Na mijn ontwerpen ben ik begonnen met het maken van de eerste idee (met audio fragment). Ik begon door mijn website padding te geven en met `calc` het `100vh / 100svh` te geven ` - ` de hoeveelheid van mijn `margin/padding` zodat de website een vast voormaat krijgt. daarna ben ik content gaan schrijven om de pagina te stylen. Ik koos er voor om de campagne een eigen identiteit te geven, hiervoor maakte ik een eigen logo om als campagne identiteit te gebruiken. Ik heb online meerdere manieren gevonden om text ui het scherm te zeten maar de screen reader het wel te laten voorlezen. Volgens veel mensen is de manier die ik nu in mijn code heb staan het meest populairst om te doen.

[Bekijk hier mijn code](https://github.com/Sascha-davidson/the-startup-responsive-interactieve-website/blob/main/mobile-first-demo/styles/styles.css#L112-L121)

![image](https://user-images.githubusercontent.com/112861160/214841176-e655e7b2-d99d-4e1d-9eb9-d941c4d1194e.png)

Deze oplossing werkt voor mij, maar niet de helle screen reader werkt. Ik weet niet of het komt door deze manier of door dat mijn html niet goed gestructureerd is. Ik ga dit nog niet veder testen, omdat ik mijn 2de idee wil gaan maken en testen of het werkt. Ik dacht ook dat ik mensen mee kan nemen met de verstopte website door de short cut te geven hoe ze de screen reader aanzeten. deze staat uit en word aangezet met `display: block` vanaf screen size `1000px` ongeveer. Verder was het alleen nog mijn screen reader opnemen en deze te bewerken dat het meteen begint.

Deze pagina ben ik nooit meer me verder gegaan.

![image](https://user-images.githubusercontent.com/112861160/214568205-77fd8660-6662-4f02-96ef-8708717522cb.png)

### idee 2<br>
[zie idee 2](https://sascha-davidson.github.io/the-startup-responsive-interactieve-website/mobile-first-demo/idee-2.html)

> deze pagina is niet meer zoals hij eerst was ik ben in het docement verder gaan werken en heb deze later terug gezocht. Het idee van de pagina en uitwerking gaf mij inspiratie voor mijn laatste resultaat.

ik begon door de design van idee 1 aan te passen. De elementen die ik niet nodig had heb ik verwijderd en ben daarna nieuwe elementen gaan maken. Ik wilde een website in een website maken als design. doordat ik 2 lagen over elkaar moet zetten heb ik zitten rotzooien met `position: absolute`, `z-index` & `padding/margin`. Deze werkte niet mee omdat een object absolute is en de styling daar ander voor werkt. Uiteindelijk heb ik het voor elkaar gekregen maar netjes was het niet. het eerste dat ik ging testen was of de `blur + clip-path` werkte. 

toen deden we de tweede code review, bij deze was ik meer vastgehouden dat het bij mij gedaan werd omdat we bij de eerste mij niet echt gedaan hadden vangwege tijd te kort. Dit was ook het geval bij de tweede maar ik wilde met een docent naar mijn website kijken. Ik kreeg snel een issues van Justis over mijn ontwerp, waarom een pagina in een pagina je kan ook een helle website/pagina maken. Hierdoor ben ik gaan testen door mijn idee naar een helle pagina te zeten. Dit heb ik getest door mijn document aan te passen om te kijken of het kan. Vandaar dat het document er nu best raar uit ziet. 
>Voor dit idee heb ik een nieuwe schets gemaakt [( zie deze in ontwerp)](https://github.com/Sascha-davidson/the-startup-responsive-interactieve-website/wiki/2-Ontwerpen-%F0%9F%8E%A8). 

![image](https://user-images.githubusercontent.com/112861160/214568919-4460e012-c5fe-42e0-ba34-8cddce16ea16.png)

### idee 2-v2<br>
[zie idee 2 versie 2 uitwerking](https://sascha-davidson.github.io/the-startup-responsive-interactieve-website/mobile-first-demo/index-v2.html)
>Deze website heb in op snel tempo moeten maken omdat nog geen 6 dagen later de deadline is. Ik heb 4 van de 6 dagen gewerkt aan mijn bestand (vrijdagavond, maandag, dinsdag & woensdag). Ik werkte volle dagen om mijn website mooi te maken.

Ik heb besloten om de pagina die ik in Illustrator heb gemaakt te maken in code. Om dit ontwerp te maken ben ik vanaf 0 begonnen met mijn code schrijven. Ik heb special een nieuwe CSS & JS bestand gemaakt zodat ik mijn andere document niet ga aanpassen.  In mijn hoofd heb ik zitten denken hoe ik mijn bestand moet maken als ik met `position: absolute`, `z-index` & `padding/margin` beide pagina's ga stylen. De eerste regel die ik mezelf gaf is dat ik geen boom aftakking mag maken vanuit `header`, alleen zijn kinderen en kleinkinderen. Ik heb eerst 1 pagina zitten stylen zoals ik het wil. Bij dit proces heb ik veel technieken gebruikt die we hebben behandeld in de les, zoals: ` animatie ` ` Custom Properties ` ` Javascript ` ` @media screen ` `enz`. 
<br><br><br>
Het volgende is best veel tekst maar dit is mijn trots voor deze website.

Toen de pagina ge-styled is zoals ik het wilde, heb ik het gekopieerd en in de `main` gezet. toen was het even kijken hoe ik de `main` onder de header zet. Ik heb het `position: absolute; top: 0; left: 0;` gemaakt hierdoor kwam het boven de header te staan. Toen heb ik op mijn `body{ display: flex; flex-direction: collume; ` hierdoor kan ik de `zindex` aanpassen van mijn `header` en `main`. Nu werkten het, maar toen ik thuis mijn website op mijn monitor bekeek werken het niet. Mijn header heeft een `max-width + margin: 0 auto;`. Hierdoor werkte het niet voor mensen met een te groot scherm. Toen bedacht ik me de we♥web van de meneer van We Transver hoe hij een ogen op een banane heeft gezet. Hij dee `position: absolute; top: 50%; left: 50% transform: translate(-50% -50%)` ik snapte niet waarom hij het dat dee maar dat was om te zorgen dat image altijd in het midden blijft staan als de screen size anders is. Dit heb ik kunnen gebruiken op mijn website door mijn `main` ook een `max-width` te geven en dan `left: 50% transform: translateX(-50%)` zodat mijn pagina ook in het midden gaat staan. 

[bekijk hier mijn code](https://github.com/Sascha-davidson/the-startup-responsive-interactieve-website/blob/main/mobile-first-demo/styles/styles-v2.css#L107-L138)

![image](https://user-images.githubusercontent.com/112861160/214839370-8c4a59f1-06e8-45e1-8440-3dfbde4ad1b0.png)

Ik en een paar andere studenten hebben met Joost een gesprek gehouden over ` PX, REM of EM `en waarom EM handig is. Dit is iets dat ik bij dit project heb zitten toevoegen om te kijken wat ik er mee kan en hoe het werkt. Ik heb mijn `body font size ` op 16REM gezet zodat ik kan berekenen hoe groot ik de rest van mijn fonts kan/wil krijgen.


IK heb ook veel dingen moeten uitzeten voor screen readers omdat ik 1 lay-out maak voor mensen met een 1 lay-out voor mensen zonder screen reader, Maar bij deze wilde ik ook dat mensen niet zomaar de achtergrond kunnen selecteren zo ik heb deze ook uit moeten zeten. Doordat ik allemaal dingen uit en aan moet zetten heb meer diepte gekregen in hoe het werkt en waar je het moet doen. Ondank dat ik het op veel plekken heb gedaan werkt het niet overal. 

Ook heb ik mijn tekst laten schrijven door ChatGPT. Dit leek mijn een gaaf iets om uit te proberen. Hierdoor heb ik veel teksten gekregen om op mijn website te zeten. Toen het te veel teksten waren heef hij het voor mijn zitten samenvatten. ChatGPT is ook een leuke ervaring die ik heb gebruikt.
<br><br><br>
Nu is mijn tijd op en moet ik de fouten/imperfecties die er zijn er in laten zitten.

![image](https://user-images.githubusercontent.com/112861160/215067798-79826f0a-2c83-4d9e-a05d-3b5c856be9b4.png)

<br><br><br>
## Eerste sprint:

### Planning eerste sprint:
* Debrief schrijven
* Kennismaken met de data
* Concept bedenken

De eerste dag van het project kregen we uitleg over het project en gingen we met de opdrachtgever kennismaken en de opdracht bespreken. Het kennismaken was erg leuk en de opdracht is mij goed duidelijk geworden. Tevens hebben we tijdens deze meeting de data gezien waarmee we moeten gaan werken bij dit project. Dat vind ik er op het eerste gezicht nog best wel lastig uitzien. Maar ik ben daar in de volgende twee dagen mee gaan stoeien en heb daar wel een goed begin mee kunnen maken. 

Omdat ik eerst wel voor mezelf op een rijtje wilde hebben welke data ik daadwerkelijk ging gebruiken, besloot ik om mijn concept te gaan schetsen. 

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/Schets.jpg" width="650">

Omdat ik de laadpalen op een kaart wil gaan tonen, besluit ik om daar ook een API voor te gaan zoeken. Ik kom uit op de Mapbox API. Ik heb best wel moeite gehad om het aan de praat te krijgen, maar toen het eenmaal werkte had ik wel gelijk een mooie kaart die ik op mijn website kon gaan tonen.

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/Kaart.png" width="650">

Met deze API kan je ook punten aan je kaart toevoegen. Dit was wederom best wel lastig. Ik moet eerst de data uit de shell recharge API krijgen en daarna moest ik dit zo omzetten dat de punten ook daadwerkelijk op de kaart getoond zouden worden. Hieronder is de code te zien waarmee ik zowel de punten op de kaart heb kunnen zetten als de popup die opent als je op een punt klikt.

```js
const socket = io();
const div = document.querySelector('#error');
let dataMap

mapboxgl.accessToken =
    'pk.eyJ1IjoibG90dGVrb2JsZW5zIiwiYSI6ImNsM2s3MmtydjAwM2szY3A1ODJycHZycHUifQ.0bLXdbWjqYSzKUjW0r1rLw';
const map = new mapboxgl.Map({
    container: 'map', // container ID
    style: 'mapbox://styles/mapbox/streets-v11', // style URL
    center: [-74.5, 40], // starting position [lng, lat]
    zoom: 12, // starting zoom
    center: [4.899431, 52.379189]
});

const getUserLocation = () => {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(userPosition, ErrorPermissionDenied);
    } else {
        div.innerHTML = 'The browser does not support geolocation';
    }
}

const userPosition = location => {
    const latitude = location.coords.latitude;
    const longitude = location.coords.longitude;

    map.flyTo({
        center: [longitude, latitude],
        speed: 1
    });

    socket.emit('location', {
        latitude,
        longitude
    })
}

const ErrorPermissionDenied = error => {
    if (error.PERMISSION_DENIED) {
        div.innerHTML = 'The user has denied the request for Geolocation.';
    }
}
getUserLocation();

let geojson = {
    type: 'ChargingStations',
    features: [{
        type: 'Station',
        geometry: {
            type: 'Point',
            coordinates: [-77.032, 38.913]
        },
        properties: {
            title: 'Mapbox',
            description: 'Washington, D.C.'
        }
    }],

};

socket.on('show-charge-points', data => {
    data.forEach(data => {
        let dataForMap = {
            type: data.markerType,
            geometry: {
                type: 'Laadpunt',
                coordinates: [data.coordinates.longitude, data.coordinates.latitude]
            },
            properties: {
                title: 'Laadpunt',
                description: 'Dit is een laadpunt'
            }
        };
        geojson.features.push(dataForMap)
    })
    console.log(geojson)

    // add markers to map
    geojson.features.forEach(element => {
        // create a HTML element for each feature
        const el = document.createElement('div');
        el.className = 'marker';
        console.log('hoi')

        // make a marker for each feature and add to the map
        new mapboxgl.Marker(el).setLngLat(element.geometry.coordinates).setPopup(
            new mapboxgl.Popup({
                offset: 25
            }) // add popups
            .setHTML(
                `<h3>${element.properties.title}</h3><p>${element.properties.description}</p>`
            )
        ).addTo(map);
    });

})
```

Bij het laden van de laadpalen kijk ik naar de locatie van de gebruiker. Hiervoor gebruik ik sockets, zodat ik de latitude en longitude kon gebruiken bij het ophalen van laadpunten vanuit de Shell Recharge API.

## Tweede sprint


### Planning tweede sprint:

* Pop-ups maken bij de laadpunten
* Uitvinden met welke data ik de duurzaamheid van een laadpaal kan bepalen
* Op papier zetten hoe ik voor de gebruiker inzichtelijk ga maken hoe niet duurzaam of duurzaam het laden is bij de laadpaal die ze kiezen.

De pop-ups bij de laadpunten werken nu en tonen voor nu alleen de provider van de laadpaal en of de laadpaal beschikbaar is of niet. Dit is niet wat ik er uiteindelijk in wil hebben staan, maar omdat het data ophalen voor de duurzaamheid nog niet is gelukt is het voor nu even zo. Verder heb ik een zoekveld toegevoegd, waarmee men op locatie kan zoeken. Wat ik nu nog voor elkaar wil krijgen, is dat op het moment dat je zoekt dat dan de laadpunten bij die locatie worden getoond.

En dag nadat ik de zoekfunctie had toegevoegd, is het me gelukt om dan ook de laadpalen bij die locatie in te laden. Dit doe ik op de volgende manier:
```js
const geocoder = new MapboxGeocoder({
    // Initialize the geocoder
    accessToken: mapboxgl.accessToken, // Set the access token
    mapboxgl: mapboxgl, // Set the mapbox-gl instance
    marker: true // Do not use the default marker style
});

// Add the geocoder to the map
map.addControl(geocoder);
geocoder.on('result', (e) => {

    const longitude = e.result.center[0];
    const latitude = e.result.center[1];

    socket.emit('location', {
        latitude,
        longitude
    })
})
```

Verder heb ik de energieproviders aan de laadpalen gekoppeld en op die manier ook de gram COs per kWh aan de laadpaal gekoppeld. Dat heb ik op deze manier gedaan:
```js
.then(data => data.map(data => {
            let operatorName = data.operatorName;
            if (operatorName == 'PitPoint') {
                data.operatorName = 'TotalGasPower';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Allego') {
                data.operatorName = 'Vattenfall';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Community by Shell Recharge') {
                data.operatorName = 'EnergieDirect';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'EV-Box') {
                data.operatorName = 'Engie';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Alfen') {
                data.operatorName = 'Vandebron';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'E-Flux') {
                data.operatorName = 'BudgetEnergie';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'LastMileSolutions') {
                data.operatorName = 'Engie';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Fastned') {
                data.operatorName = 'GreenChoice';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'BlueMarble Charging') {
                data.operatorName = 'Sepa';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Shell Regarge') {
                data.operatorName = 'EnergieDirect';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Eneco') {
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Vattenfall') {
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.operatorName) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            }
            return data;
```

Ik vind dit zelf nog niet de meest mooie code, maar weet op dit moment nog geen betere manier om het te schrijven.

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/proces-week2.png" width="400">

Op dit moment ziet de website er op deze manier uit. Ik heb nu informatie over de laadpaal in de popup bij de laadpaal gezet. Uiteindelijk ben ik van plan om dit visueel weer te geven.

### Design review
- In januari moet je 15 bomen planten om je CO2 uitstoot te compenseren, dus dat je bijhoudt per laadsessie hoeveel bomen dat kost
- Schermen bouwen met wat je wilt gaan doen
- Als je aan het laden bent dat je bijvoorbeeld een boom hebt waar de blaadjes steeds vanaf vallen.
- Focus op het compenseren van je laadsessies
- Ook de schaal maken met de bomen erin verwerkt

### Code review
- Issues koppelen aan commits
- Modulair maken
- States (zero, default, error)
- Als je locatie niet wil aanzetten, dat je dan gebruiker locatie laat kiezen
- Voor de schaal kan je nog kijken of je d3 kan gebruiken
- Je kan de gebruiker de keuze geven of je relatief of absoluut wilt. Dus wil je op basis van hoe het nu is weten waar je het meest duurzaam kan laden of wil je weten wanneer je het beste kunt gaan laden. (Dit zijn future opties, als je eraan toe komt is het mooi meegenomen anders niet)

## Derde sprint

### Planning derde sprint:

* Schaal voor de duurzaamheid maken
* Duurzaamheid koppelen aan laadpalen
* De iconen weergeven op basis van de duurzaamheid
* Popup de laadpalen zijn op dit moment duurzaam/niet duurzaam op basis van gemiddelde

Het is me gelukt op de duurzaamheid te koppelen aan de laadpalen. Dit is wel lastig geweest, maar ik ben blij dat het is gelukt. Ik moest de data van de providers met de waarde van de hoeveelheid CO2 per kWh koppelen aan de laadpalen die die provider hebben. 

Verder is het me ook gelukt om verschillende markers aan de kaart toe te voegen, zodat ik nu dus zowel rode als groene iconen op de kaart heb. Dit heeft best wel lang geduurd, omdat er op internet veel stond over layers en dat je het daarmee kon doen. Maar dat werkte niet bij mij. Uiteindelijk heb ik het op deze manier gedaan:

```js
const generateMapMarkers = (geojson, average) => {
        geojson.features.forEach((singleMarker) => {
            const HTMLMarker = document.createElement('div')
            if (singleMarker.properties.sustainability <= average) {
                HTMLMarker.className = 'custom-marker-green';
            } else if (singleMarker.properties.sustainability >= average) {
                HTMLMarker.className = 'custom-marker-red';
            }

            const marker = new mapboxgl.Marker(HTMLMarker, {
                    scale: 0.5,
                })
                .setLngLat([singleMarker.geometry.coordinates[0], singleMarker.geometry.coordinates[1]]).setPopup(
                    new mapboxgl.Popup({
                        offset: 25
                    }) // add popups
                    .setHTML(
                        `<h3>${singleMarker.properties.title}</h3><p>${singleMarker.properties.description}</p><a id="startLoading" href="/laadsessie">Start laden</a>`
                    )
                )
                .addTo(map);
        })
    }
```

Hierbij zeg ik dus als de waarde van de sustainability kleiner is dan het gemiddelde, dan moet je de markers de class 'custom-marker-green' geven. Als de waarde groter is dan het gemiddelde dan moet je de markers de class 'custom-marker-red' geven. Hiermee zorg ik er dus voor dat er verschillende markers op de kaart getoond worden. Dit is tevens ook te zien in de afbeeldingen hieronder. 

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/welkom-week3.png" width="350"><img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/map-week3.png" width="350">

In de eerste afbeelding is ook te zien dat ik een zero state heb toegevoegd. Ik leg hierbij de gebruikers uit waar de applicatie voor dient en hoe ze de applicatie kunnen gebruiken.

### Design review
- Antwoord op vraag of er geen duurzamere is
- Titel aanpassen: Deze laadpaal is niet zo heel erg duurzaam
- Minder punten wanneer het dus eigenlijk op dit moment niet duurzaam is op te laden, maar je wel kiest voor de meest duurzame laadpaal

### Code review
- Hoe kan ik de data van de laadpaal doorgeven naar een andere pagina? Door in url ?uniquekey=3535645 te plaatsen 
- Is optimalisatie: Fog of war, alleen laden welke laadpalen er in de viewport te zien zijn

## Vierde sprint

### Planning vierde sprint: 
* Oranje iconen toevoegen door schaal aan te passen
* Customer journey compleet maken
* Service worker toevoegen voor offline pagina
* Manifest.json file toevoegen zodat gebruiker website op beginscherm kan zetten 
* Popup toevoegen wanneer gebruiker locatie delen niet heeft toegestaan, uitleggen dat ze dit wel kunnen doen of dat ze de zoekfunctie kunnen gebruiken

Deze week heb ik de popup toegevoegd voor wanneer de gebruiker het delen van de locatie niet heeft toegestaan, zoals hieronder te zien is.

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popup-location.png" width="350">

Daarbij heb ik een service worker toegevoegd voor het renderen van een offline pagina en heb ik het manifest.json bestand toegevoegd. Door het toevoegen van het bestand manifest.json kan de gebruiker als het ware de website op zijn haar beginscherm plaatsen. Dit geeft dan het gevoel van een app. 

De oranje iconen zijn ook toegevoegd als tussenstap tussen wel en niet duurzaam.

Verder heb ik nog verschillende pagina's toegevoegd. Als je op een groen icoon klikt, dan ga je naar deze pagina:

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/pagina-duurzaam.png" width="350">

Hierop geef ik de gebruiker een beloning in de vorm van punten. Hiermee kan de gebruiker sparen voor het planten van een nieuwe boom. Daarmee probeer ik dus de gebruiker te motiveren om voor een zo duurzaam mogelijke laadpaal te kiezen. 

Als je op de oranje iconen klikt, kom je op deze pagina:

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/pagina-redelijkduurzaam.png" width="350">

Op deze pagina probeer ik de gebruiker te motiveren om te kiezen voor een duurzamere laadpaal. Ik laat voor nu een afbeelding zien waarop een groene laadpaal getoond wordt. Dit wil ik nog met echte data e.d. maar voor nu heb ik dat nog niet werkend. Verder heb ik een animatie van een boom die zijn blaadjes verliest toegevoegd om de gebruiker te laten zien dat deze laadsessie niet goed is voor het klimaat.

Als je op de rode iconen klikt, kom je op deze pagina:

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/pagina-nietduurzaam.png" width="350">

Op deze pagina probeer ik ook de gebruiker te motiveren om te kiezen voor een duurzamere laadpaal. Ik laat voor nu een afbeelding zien waarop een groene laadpaal getoond wordt. Dit wil ik nog met echte data e.d. maar voor nu heb ik dat nog niet werkend. Verder heb ik een animatie van een boom die zijn blaadjes verliest toegevoegd om de gebruiker te laten zien dat deze laadsessie niet goed is voor het klimaat.

### Feedback opdrachtgever
- Probeer te zorgen voor een meer webapplicatie idee, dus pwa (manifest.json)
- Tekst 100 meter verder lopen is niet zo erg aanpassen naar het is 100 meter verder lopen, dit kost je ongeveer 2 minuten
- Kijken of ik kleur en vorm misschien kan combineren voor de duurzaamheid aanduiding


## Reflectie


### Reflectie per vak

1. **CSS To The Rescue**

   Bij het vak CSS To The Rescue was het eigenlijk van belang dat je zoveel mogelijk CSS technieken moest uitproberen. Dat heb ik toen ook gedaan, maar omdat het project van de meesterproef wel een serieuze opdracht is. Heb ik besloten om een paar dingen die ik bij CSS To The Rescue heb geleerd in dit project toe te passen. Zo maak ik bijvoorbeeld gebruik van custom properties om kleuren te definiëren die ik vaak gebruik en ook de waarde voor de border-radius die ik in dit project voor veel elementen gebruik heb ik in een custom property gezet. Hierdoor kan je als je een kleur wil aanpassen dit eenvoudig op    één plek aanpassen en wordt het op alle elementen waar die kleur op staat aangepast. Hierdoor maak ik het mezelf makkelijker.

   Verder heb ik ook een animatie van een boom toegevoegd, waarbij ik gebruik maak van de animation-delay waar ik in het vak CSS To The Rescue ook kennis mee had gemaakt. 

   Daarnaast zorg ik voor een aangename ervaring doordat de inhoud, vorm en interactie één geheel vormen.

2. **WAFS**

   Bij het vak WAFS zijn we gaan werken met Express en NodeJS. Dit had ik daarvoor wel een keer eerder gedaan, maar ik had er nog niet heel veel ervaring mee. Tijdens de minor heb ik overigens heel vaak hiermee gewerkt, waardoor ik dit nu eigenlijk vrij eenvoudig vind om mee te werken. Ik kan een project nu heel eenvoudig met Express en NodeJS opzetten. Dit heb ik dan ook bij de meesterproef gedaan. Daarbij hebben we in het vak WAFS onze code vaak gerefactored. Dat heb ik bij het project van de meesterproef dan ook gedaan. In de laatste week heb ik mijn lange client side JavaScript bestand opgedeeld in modules. Dit maakt de code een stuk overzichtelijker

3. **Browser Technologies**

   Ik vond het bij dit project lastig om de dingen uit het van Browser Technologies toe te passen. Zo werkt mijn applicatie bijvoorbeeld niet als de gebruiker JavaScript uitzet. Dit heb ik overigens met Koop wel besproken en hij gaf aan dat het niet erg is als het echt niet anders kan. Verder zijn er wel een paar dingen die ik in dit project heb toegepast:

   * Custom properties worden niet overal goed ondersteund. Daarom heb ik een fallback toegevoegd voor elementen die kleuren of waardes krijgen door middel van custom properties. Zodat wanneer deze niet ondersteund worden, de elementen wel nog een kleur hebben.  
   * @supports en @supports not gebruikt in de CSS, hiermee zorg ik ervoor als dingen niet ondersteund worden, ik wel een andere styling toepas.
   * JavaScript feature detection toegepast. Zoals bijvoorbeeld hier:

   ```js 
   const getUserLocation = () => {
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(userPosition, ErrorPermissionDenied);
        } else {
            popupErrorSupport.style.display = 'block';
        }
    }
   ```
   Hiermee check ik eerst of navigator.geolocation ondersteund wordt. Als dat zo is dan wordt de code uitgevoerd. Als het niet zo is dan wordt 
 er een popup getoond waarin staat: 'De browser support geolocation niet'. 
   * Sockets, omdat ik sockets.io gebruik is er een ingebouwde fallback. Hier hoef ik dus verder zelf niks voor te bedenken.

4. **Progressive Web Apps**

   Bij het vak Progressive Web Apps was het vooral van belang om de performance van je app te verhogen. Maar ik vond het wel lastig om dat bij dit vak nog toe te voegen, omdat ik daar nog maar weinig tijd voor had om te implementeren. Maar om ervoor te zorgen dat ik een custom offline pagina kon maken, heb ik een service worker toegevoegd. Daarbij is ook de manifest.json file aan het project toegevoegd. Hiermee heb ik ervoor gezorgd dat de gebruiker de applicatie als een soort app kan gebruiken. Op een iPhone kan je de website bijvoorbeeld op je beginscherm plaatsen, waardoor het net een app is. Dit is iets wat de klant ook bij mij als feedback had gegeven. Ze zouden het heel tof vinden als het een progressive web app gevoel zou hebben, dus dat heb ik ook toegevoegd. 

   Daarnaast heb ik de package compression gebruikt. Daarmee worden verzoeken die door de middleware gaan, gecomprimeerd. Dit is een manier om de performance te verbeteren. 

5. **Real Time Web**

   Bij het vak Real Time Web hebben we geleerd om te werken met Sockets. Dit heb ik in dit project ook gebruikt. Om real time de locatie van de gebruiker binnen te krijgen, heb ik gebruik gemaakt van sockets.io. Hiermee haal ik client side de locatie van de gebruiker op, die verstuur ik met sockets naar de server. Op de server haal ik vervolgens de data van de laadpalen binnen in de regio van de locatie van de gebruiker. De data die ik dan daarmee ophaal, verstuur ik vervolgens met behulp van sockets weer naar de client, zodat de laadpalen op de kaart geladen kunnen worden. 

6. **Human Centered Design**

   Ik heb tijdens het vak Human Centered Design een trainingsschema ontworpen voor Larissa, een topsportster die blind is. Daarin heb ik dus een schema gemaakt die voor haar heel goed te gebruiken was. Bij dit project was het alleen wat minder belangrijk om voor een blind persoon deze applicatie te maken, want mensen die niks kunnen zien mogen ook niet autorijden. Wel heb ik een aantal eenvoudige dingen toegevoegd die het makkelijker maken om met behulp van de tab-toets gemakkelijker door de app heen te gaan. Dit heb ik gedaan door ```tabindex``` toe te voegen. Op de kaart was dit overigens wat lastiger om goed voor elkaar te krijgen. 

   Verder heb ik op de kaart verschillende iconen staan voor de laadpalen. Hiermee beeld ik uit hoe duurzaam een laadpaal is. Deze iconen hebben kleuren: rood, oranje en groen. Maar om rekening te houden met mensen die kleurenblind zijn, heb ik in deze iconen ook afbeeldingen geplaatst waaruit de gebruiker ook kan opmaken of het om een duurzame of niet duurzame laadpaal gaat. 

### Hoe is het project gegaan?

Tijdens het schrijven van de reflectie van de vakken, besef ik dat er toch wel veel van de vakken terugkomt in mijn applicatie. Ik heb tijdens de minor al een hoop geleerd, maar ik besef hiervan vaak al niet meer dat ik dit toepas. Tijdens dit project heb ik mezelf ook eigenlijk best wel verbaasd over hoeveel ik voor elkaar heb gekregen en dat is dan gelukt door de dingen die ik allemaal tijdens de minor heb geleerd. 

De meesterproef zelf vond ik in het begin nog wel lastig en wist ik nog niet helemaal welke kant ik op wilde met mijn applicatie. We waren allemaal wel een beetje in dezelfde richting aan het werken en ik wilde me juist gaan onderscheiden. Ik heb me daarom echt heel erg gefocust op het motiveren van de gebruiker om voor de meest duurzame laadpaal te kiezen. Daar heb ik geprobeerd een soort van spel element voor te gebruiken. Als de gebruiker nu namelijk kiest voor een duurzame laadpaal krijgt hij veel punten. Als de gebruiker dan op een gegeven moment duizend punten heeft, dan kan hij een boom planten. Ik ben daarbij blij hoe dat uiteindelijk is geworden. 

Ik ben zelf erg tevreden met het eindresultaat en van de opdrachtgever kreeg ik eigenlijk ook alleen maar positieve feedback. Dit is de feedback die zij gaven bij de eindpresentatie:

Je motiveert de gebruiker erg goed om voor de duurzame keuze te gaan. En heel tof om er een soort spelelement in te hebben toegevoegd. En dat je daardoor de gebruiker echt probeert over te halen om voor de duurzame laadpalen te kiezen.  In de toekomst zou je zelfs een soort van tamagotchi met de boom kunnen uitwerken, dus dat je je boom levend moet houden door duurzaam te laden. 
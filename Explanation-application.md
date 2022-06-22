## Explanation of the project with the code explained

The user story I chose is: 

**Find the best charging station**

As an electric driver, I would like to know at which charging station I can charge most sustainably, so that I can charge my car as sustainably as possible.

To help the user to find the most sustainable charging station, this is what I created:

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/project.gif" width="350" alt="gif of application">

To introduce the user to the application there is a zero state. 

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/zerostate.png" width="300">

Then on the next page I create map of the Netherlands. To create the map I used mapbox. The map is created with the following code:

```js
const getUserLocation = () => {
  if (navigator.geolocation) {
      navigator.geolocation.getCurrentPosition(userPosition, ErrorPermissionDenied);
  } else {
      errorMessage.innerHTML = 'The browser does not support geolocation';
  }
}

window.addEventListener('load', function () {
    document.getElementsByClassName("mapboxgl-ctrl-geolocate")[0].click();
}) //make location of user visible on page load

const generateMapMarkers = (geojson, average) => {
    geojson.features.forEach((singleMarker) => {
        const HTMLMarker = document.createElement('div')
        if (singleMarker.properties.sustainability <= average && singleMarker.properties.availibility == 'Available') {
            HTMLMarker.className = 'custom-marker-green';
            const marker = new mapboxgl.Marker(HTMLMarker, {
                    scale: 0.5,
                })
                .setLngLat([singleMarker.geometry.coordinates[0], singleMarker.geometry.coordinates[1]]).setPopup(
                    new mapboxgl.Popup({
                        offset: 25
                    }) // add popups
                    .setHTML(
                        `<div><img id="popup-img" src="/images/green-point.png"><h3 tabindex="0">Duurzame laadpaal</h3></div><p><strong>Beschikbaarheid: </strong>Beschikbaar</p><a id="startLoading" href="/duurzaam">Meer informatie</a>`
                    ) // give popups the title, description and a button
                )
                .addTo(map); // add markers and popups to map
            HTMLMarker.addEventListener('focus', (event) => {
                marker.togglePopup()
            });

        } else if (singleMarker.properties.sustainability > average && singleMarker.properties.sustainability <= average + 3 && singleMarker.properties.availibility == 'Available') {
            HTMLMarker.className = 'custom-marker-orange';
            const marker = new mapboxgl.Marker(HTMLMarker, {
                    scale: 0.5,
                })
                .setLngLat([singleMarker.geometry.coordinates[0], singleMarker.geometry.coordinates[1]]).setPopup(
                    new mapboxgl.Popup({
                        offset: 25
                    }) // add popups
                    .setHTML(
                        `<div><img id="popup-img" src="/images/orange-point.png"><h3 tabindex="0">Redelijk duurzame laadpaal</h3></div><p><strong>Beschikbaarheid: </strong>Beschikbaar</p><a id="startLoading" href="/redelijkduurzaam">Meer informatie</a>`
                    ) // give popups the title, description and a button
                )
                .addTo(map); // add markers and popups to map
            HTMLMarker.addEventListener('focus', (event) => {
                marker.togglePopup()
            });
        } else if (singleMarker.properties.sustainability > average + 3 && singleMarker.properties.availibility == 'Available') {
            HTMLMarker.className = 'custom-marker-red';
            const marker = new mapboxgl.Marker(HTMLMarker, {
                    scale: 0.5,
                })
                .setLngLat([singleMarker.geometry.coordinates[0], singleMarker.geometry.coordinates[1]]).setPopup(
                    new mapboxgl.Popup({
                        offset: 25
                    }) // add popups
                    .setHTML(
                        `<div><img id="popup-img" src="/images/red-point.png"><h3 tabindex="0">Niet duurzame laadpaal</h3></div><p><strong>Beschikbaarheid: </strong>Beschikbaar</p><a id="startLoading" href="/nietduurzaam">Meer informatie</a>`
                    ) // give popups the title, description and a button
                )
                .addTo(map); // add markers and popups to map
            HTMLMarker.addEventListener('focus', (event) => {
                marker.togglePopup()
            });
        } else if (singleMarker.properties.availibility != 'Available') {
            HTMLMarker.className = 'custom-marker-grey';
            const marker = new mapboxgl.Marker(HTMLMarker, {
                    scale: 0.5,
                })
                .setLngLat([singleMarker.geometry.coordinates[0], singleMarker.geometry.coordinates[1]]).setPopup(
                    new mapboxgl.Popup({
                        offset: 25
                    }) // add popups
                    .setHTML(
                        `<div><img id="popup-img" src="/images/grey-charge.png"><h3 tabindex="0">Niet beschikbare laadpaal</h3></div><p><strong>Beschikbaarheid:</strong> Niet beschikbaar</p><a id="startLoading" href="/nietduurzaam">Meer informatie</a>`
                    ) // give popups the title, description and a button
                )
                .addTo(map); // add markers and popups to map
            HTMLMarker.addEventListener('focus', (event) => {
                marker.togglePopup()
            });
        } // based on the sustainabilty the icons will load with the right color
    })
}

mapboxgl.accessToken =
    'pk.eyJ1IjoibG90dGVrb2JsZW5zIiwiYSI6ImNsM2s3MmtydjAwM2szY3A1ODJycHZycHUifQ.0bLXdbWjqYSzKUjW0r1rLw';
const map = new mapboxgl.Map({
    container: 'map', // container ID
    style: 'mapbox://styles/mapbox/streets-v11', // style URL
    zoom: 17, // starting zoom
    center: [4.899431, 52.379189]
});

const userPosition = location => {
    const latitude = location.coords.latitude; // set latitude
    const longitude = location.coords.longitude; // set longitude

    map.flyTo({
        center: [longitude, latitude], // let the map fly to the users location
        speed: 1
    });

    socket.emit('location', {
        latitude,
        longitude
    }) // give latitude and longitude to the sockets, so it can be used server side
}

const ErrorPermissionDenied = error => {
    if (error.PERMISSION_DENIED) {
        popupError.style.display = 'block'; // when user denied permission for location the popup will be displayed
    }
}
getUserLocation();

let geojson = {
    type: 'ChargingStations',
    features: [],
}; // create the geojson object for the points on the map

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
                description: '\nBeschikbaarheid: ' + data.status + '\nGram CO2 uitstoot per kWh: ' + data.sustain,
                operator: data.operatorName,
                sustainability: data.sustain,
                availibility: data.status
            }
        };
        if (data.provider === 'Unknown') {
            data.sustain = average // this is not the best solution, but not all providers are known, so I still give them a sustain number so that they will be shown on the map
        }
        geojson.features.push(dataForMap) // for every data object the above will be add to the geojson object
    })

    const calculateAverage = (data) => {
        average = 0;
        let sum = 0;
        for (let i = 0; i < data.length; i++) {
            if (isFinite(data[i].sustain)) { //The global isFinite() function determines whether the passed value is a finite number. 
                //If needed, the parameter is first converted to a number. Source: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isFinite
                sum += data[i].sustain;
            }
        }
        return sum / data.length
    }
    average = calculateAverage(data) // we need to calculate the average to make a scale for the loading points

    generateMapMarkers(geojson, average)
    loading.style.display = 'none';
})

const geocoder = new MapboxGeocoder({
    // Initialize the geocoder
    accessToken: mapboxgl.accessToken, // Set the access token
    mapboxgl: mapboxgl, // Set the mapbox-gl instance
    marker: true, // Do not use the default marker style
    flyTo: {
        zoom: 14, // If you want your result not to go further than a specific zoom
    },
    marker: {
        color: 'blue'
    }
}); // with the geocoder the user can search for another place on the map

map.addControl(geocoder); // Add the geocoder to the map

geocoder.on('result', (e) => {
    const longitude = e.result.center[0];
    const latitude = e.result.center[1];

    map.flyTo({
        center: [longitude, latitude],
        speed: 2,
        curve: 0.7,
    });

    socket.emit('location', {
        latitude,
        longitude
    })
})

map.addControl(
    new mapboxgl.GeolocateControl({
        positionOptions: {
            enableHighAccuracy: true
        },
        // When active the map will receive updates to the device's location as it changes.
        trackUserLocation: true,
        // Draw an arrow next to the location dot to indicate which direction the device is heading.
        showUserHeading: true
    }),
    'bottom-right'
);
```

If the user does not give permission to sharing their location, then this popup will show:

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popup-location.png" width="300">

If the user gives permission to sharing their location, then the map will automatically load the charging stations at their location. These charging stations are displayed with different icons. The green icons stand for sustainable charging stations. The orange icons stand for reasonably sustainable charging stations. And the red icons stand for  unsustainable charging stations. To determine whether a charging station is sustainable at that moment or not I calculate the average of the 
co2 emissions. I do that like this:

```js
const calculateAverage = (data) => {
    average = 0;
    let sum = 0;
    for (let i = 0; i < data.length; i++) {
        if (isFinite(data[i].sustain)) { //The global isFinite() function determines whether the passed value is a finite number. 
            //If needed, the parameter is first converted to a number. Source: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isFinite
            sum += data[i].sustain;
        }
    }
    return sum / data.length
}
average = calculateAverage(data) // we need to calculate the average to make a scale for the loading points
```

As you can see in the first code block I also use sockets.io. With sockets.io I can send the users location from the client to the server. With the user location I fetch the data of the loading stations server side, like this:

```js
io.on('connection', (socket) => {
    users[socket.id] = Math.floor(Math.random() * 10000000);
    socket.join(users[socket.id]);
    users.id = users[socket.id]

    socket.on('location', async (coordinations) => {
        getChargingStations(coordinations);
    })

    socket.on('disconnect', () => {
        delete users[socket.id];
    });
});

async function getChargingStations(coordinations) {
    const latitude = coordinations.latitude;
    const longitude = coordinations.longitude;

    const url = `https://ui-map.shellrecharge.com/api/map/v2/markers/${longitude - 0.008}/${longitude + 0.008}/${latitude - 0.010}/${latitude + 0.010}/15`;
    let dataStations = null;

    const energySuppliers = await getData();
    Object.entries(energySuppliers)
        .map(supplier => {
            supplier = {
                'name': supplier[0],
                'sustain': supplier[1]._value,
            };
            SUSTAINDATA.push(supplier)
        });

    await fetch(url)
        .then(res => res.json())
        .then(data => dataStations = data)
        .then(data => data.map(data => {
            let operatorName = data.operatorName;
            if (operatorName == 'PitPoint') {
                data['provider'] = 'TotalGasPower';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Allego') {
                data['provider'] = 'Vattenfall';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Allego - Groningen and Drenthe') {
                data['provider'] = 'Vattenfall';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Community by Shell Recharge') {
                data['provider'] = 'EnergieDirect';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Blue Current') {
                data['provider'] = 'EnergieDirect';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'EV-Box') {
                data['provider'] = 'Engie';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Alfen') {
                data['provider'] = 'Vandebron';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'E-Flux') {
                data['provider'] = 'BudgetEnergie';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'LastMileSolutions') {
                data['provider'] = 'Engie';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Fastned') {
                data['provider'] = 'GreenChoice';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'BlueMarble Charging') {
                data['provider'] = 'Sepa';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Shell Regarge') {
                data['provider'] = 'EnergieDirect';
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Eneco') {
                data['provider'] = 'Eneco'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Vattenfall') {
                data['provider'] = 'Vattenfall'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'PZEM') {
                data['provider'] = 'NLE'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Abel&co') {
                data['provider'] = 'Delta'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Abel&co') {
                data['provider'] = 'Delta'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Joulz\t') {
                data['provider'] = 'Fenor'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Allego - Overijssel and Gelderland') {
                data['provider'] = 'Vattenfall'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Just Plugin') {
                data['provider'] = 'EnergyZero'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'ConnectNed') {
                data['provider'] = 'MainEnergie'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'AVIA Netherlands') {
                data['provider'] = 'NLE'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Delta-timeScore') {
                data['provider'] = 'HVC_Energie'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'EVnetNL') {
                data['provider'] = 'DGB'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else if (operatorName == 'Awesems') {
                data['provider'] = 'Essent'
                SUSTAINDATA.find((SUSTAINDATA) => {
                    if (SUSTAINDATA.name == data.provider) {
                        data.sustain = SUSTAINDATA.sustain
                    }
                })
            } else {
                if (operatorName !== SUSTAINDATA.name) {
                    data['provider'] = 'Unknown'
                }
            }
            return data;
        }))
        .catch(err => console.log(err))
    io.to(users.id).emit('show-charge-points', dataStations)
}
```

To connect the provider of the charging station to the provider of the API of the CO2 emission, I created a variable SUSTAINDATA which consists of the name of the provider and the value of the CO2 emissions. Then I connect the provider of the charging station to the other providers and add the sustain value to the data objects.

Then on the last line I send the data back to the client, so that I can render the charging stations on the map. To make sure that all the users, also people who are color blind, will understand which charging stations are sustainable or unsustainable I used color and icons to display the sustainability. 

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/icons.png" width="300">

When the user clicks on one of the icons, a popup appears. From that popup, the user can choose to see more information about that charging station.

Map | Popup 
:-------------------------:|:-------------------------:
![Map](https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/icons.png) |  ![Popup](https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popup.png) 

Then the user gets to one of the pages below. 

Sustainable | Pretty sunstainable | Unsustainable
:-------------------------:|:-------------------------:|:-------------------------:
![Map](https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/pagina-duurzaam.png) |  ![Popup](https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/pagina-redelijkduurzaam.png) |  ![Popup](https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/pagina-nietduurzaam.png) 

On the page of the sustainable charging station, I reward the user with choosing this charging station by giving him 100 points, in order to eventually be able to plant a tree. On the other pages I try to motivate the user as much as possible to choose a better charging station. For example, they get fewer or no points. And I try to get them to go to another charging station again by showing a green charging station nearby on a map. The code of these pages isn't that exciting, because these pages are mostly content. Furthermore, a map will still appear when the green button is pressed, but with this I create the map again with Mapbox in the same way. Only instead of showing all charging stations, I now only show the most sustainable one in the area. I render it with the code below:

```js
 const getMin = () => {
     return geojson.features.map(d => d.properties.sustainability);
 }

 const getMinValue = () => {
     return Math.min(...getMin());
 }
 let minValue = getMinValue(geojson);

 const minimumValue = geojson.features.find((geojson) => {
     if (geojson.properties.sustainability == minValue) {
         let minStation = geojson
         return minStation
     }
 })

 const HTMLMarker = document.createElement('div')
 HTMLMarker.className = 'custom-marker-green'
 const marker1 = new mapboxgl.Marker(HTMLMarker, {
         scale: 0.5,
     })
     .setLngLat([minimumValue.geometry.coordinates[0], minimumValue.geometry.coordinates[1]]).setPopup(
         new mapboxgl.Popup({
             offset: 25
         }) // add popups
         .setHTML(
             `<div><img id="popup-img" src="/images/green-point.png"><h3 tabindex="0">Duurzame laadpaal</h3></div><p><strong>Beschikbaarheid: </strong>Beschikbaar</p>`
         ) // give popups the title, description and a button
     )
     .addTo(map);
 map.flyTo({
     zoom: 15,
     center: [minimumValue.geometry.coordinates[0], minimumValue.geometry.coordinates[1]]
 })
 }
```
I map over all data. And I say that the lowest value of sustainability must be found. I then return the object with the lowest value. And with that, another marker is created on the map.

Then there is the last page, the profile page.

<img src="https://github.com/lottekoblens/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/pagina-profiel.png" width="300">

Here the user can see how many points he has already saved and how many he still needs to be able to plant a tree. And it also shows the last charging sessions.

That is the application I created to inform the user on which charging station in the most sustainable. And where I motivate the user to pick for the most sustainable one.
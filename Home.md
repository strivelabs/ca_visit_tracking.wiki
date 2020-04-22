## Extracting weather information

It is needed to draw the weather temperature (min and max) and precipitations per county in the dates where visit data is existent. For this, the following steps have been done:

![Design Extraction Weather to Plot](https://i.ibb.co/7YXYSsm/visitdata-covid-2.png)

**1. Extraction of history weather information.** The API that it has been used is: https://www.weatherapi.com/. This API allow to indicate a day as maximum for 30 days, retrieving the weather. To obtain more that 30 days, in the back-end a ETL process has been defined. This process stores all the daily weather information for county per state in a GCloud Batch. Sample of JSON stored in file:

`{
	"Yellowstone County": {
		region: "Montana",
		country: "United States of America",
		lat: 44.66,
		lon: -111.1,
		tz_id: "America/Denver",
		localtime: "2020-04-16 13:34",
		forecast: {
			"1583020800": {
				date: "2020-04-15",
				day: {
					maxtemp_c: 0.5,
					maxtemp_f: 32.9,
					mintemp_c: -6.7,
					mintemp_f: 19.9,
					avgtemp_c: -1.9,
					avgtemp_f: 28.7,
					maxwind_mph: 15.0,
					maxwind_kph: 24.1,
					totalprecip_mm: 6.2,
					totalprecip_in: 0.24,
					avgvis_km: 5.0,
					avgvis_miles: 3.0,
					avghumidity: 89.0,
				},
			},
			"1583971200": {
				date: "2020-04-16",
				day: {
					maxtemp_c: -1.9,
					maxtemp_f: 28.6,
					mintemp_c: -14.3,
					mintemp_f: 6.3,
					avgtemp_c: -6.6,
					avgtemp_f: 20.2,
					maxwind_mph: 10.1,
					maxwind_kph: 16.2,
					totalprecip_mm: 0.4,
					totalprecip_in: 0.02,
					avgvis_km: 9.1,
					avgvis_miles: 5.0,
					avghumidity: 79.0,
				},
			},
		},
	},
	"Gallatin County": {
		region: "Montana",
		country: "United States of America",
		lat: 46.87,
		lon: -113.99,
		tz_id: "America/Denver",
		localtime: "2020-04-17 2:16",
		forecast: {
			"1583625600": {
				date: "2020-04-16",
				day: {
					maxtemp_c: 5.3,
					maxtemp_f: 41.5,
					mintemp_c: -11.0,
					mintemp_f: 12.2,
					avgtemp_c: 0.4,
					avgtemp_f: 32.7,
					maxwind_mph: 4.7,
					maxwind_kph: 7.6,
					totalprecip_mm: 0.0,
					totalprecip_in: 0.0,
					avgvis_km: 10.0,
					avgvis_miles: 6.0,
					avghumidity: 71.0,
				},
			},
			"1583030800": {
				date: "2020-04-16",
				day: {
					maxtemp_c: 5.3,
					maxtemp_f: 41.5,
					mintemp_c: -11.0,
					mintemp_f: 12.2,
					avgtemp_c: 0.4,
					avgtemp_f: 32.7,
					maxwind_mph: 4.7,
					maxwind_kph: 7.6,
					totalprecip_mm: 0.0,
					totalprecip_in: 0.0,
					avgvis_km: 10.0,
					avgvis_miles: 6.0,
					avghumidity: 71.0,
				},
			},
			"1583539200": {
				date: "2020-04-16",
				day: {
					maxtemp_c: 5.3,
					maxtemp_f: 41.5,
					mintemp_c: -11.0,
					mintemp_f: 12.2,
					avgtemp_c: 0.4,
					avgtemp_f: 32.7,
					maxwind_mph: 4.7,
					maxwind_kph: 7.6,
					totalprecip_mm: 0.0,
					totalprecip_in: 0.0,
					avgvis_km: 10.0,
					avgvis_miles: 6.0,
					avghumidity: 71.0,
				},
			},
		},
	},
}`

**2. Cross-data weather data with visits.** The front-end reads from the Batch at GCloud the historic weather and cross the veridata visits data and the weather data, obtaining a list of the weather in the visits days. It is worth to mention that is needed to extract the selected counties and time, is not needed to represent the weather for days without visits or for counties that are not selected.

**3. Drawing the plot.** A chart per county with the weather is draw with HighCharts. The information to draw is:
* Y Axis: Temperatures Min and Max (ºF), for this an area range chart has been used.
* Y Axis: Precipitations (inches), for this a column chart has been used.
* X Axis: Epoch, day/month where are some data and weather visits.

### Notes:

Careful with the query to the weather API, it is needed to indicate `united+states` to get a correct location is not the same:

> http://api.weatherapi.com/v1/history.json?key=[]&q=montana+lewis+and+clarck+united+states&dt=2020-04-15

` {"location":{"name":"Lewis And Clark Village","region":"Missouri","country":"United States of America","lat":39.54,"lon":-95.05,"tz_id":"America/Chicago"...[]`

> http://api.weatherapi.com/v1/history.json?key=[]&q=montana+lewis+and+clarck&dt=2020-04-15

`{"location":{"name":"Lewis","region":"Bong","country":"Liberia","lat":7.3,"lon":-9.54,"tz_id":"Africa/Monrovia", ...[]`


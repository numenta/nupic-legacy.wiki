The [River View](http://data.numenta.org) data service can provide a lot of near-real-time temporal data for HTM systems to analyze. It contains thousands of data streams, many of which are updated daily or hourly. These data contain both scalar and goespatial data. The scalar data streams can be easily streamed into HTM systems, because they contain both time values and scalar data. The geospatial data in River View is largely "events over time" data, not "object movement" data, which means the current CoordinateEncoder programmed for NuPIC and HTM.Java is not sufficient to encode it.

## Aggregated Geospatial Data

One way to transform geospatial data is to aggregate it all over time. River View now provides a simple aggregation functionality for all Rivers with the `geospatial` data type (you can tell what data type a River is by looking at it's meta page, or if you see a map on the data page). 

Here are some examples of simple aggregation by specified time duration for several geospatial Rivers. Any of the data views below can be translated easily into `JSON` or `CSV` by simply changing the file extension in the URL to either `.json` or `.csv`.

- [SFPD Incidents aggregated by 6 hours since July 2, 2015](http://data.numenta.org/sfpd-incidents/sfpd-incidents/data.html?aggregate=6%20hours&since=1435852037)
- [NYPD Motor Vehicle Collisions aggregated by 1 day since July 2, 2015](http://data.numenta.org/nypd-motor-vehicle-collisions/nypd-motor-vehicle-collisions/data.html?aggregate=6%20hours&since=1435852037)
- [Chicago Tree Trim 311 Calls aggregated by 1 day since July 2, 2015](http://data.numenta.org/chicago-311/Tree%20Trim/data.html?aggregate=1%20day&since=1435852001)
- [Chicago Rodent Baiting 311 Calls aggregated by 1 day since July 2, 2015](http://data.numenta.org/chicago-311/Rodent%20Baiting/data.html?aggregate=1%20day&since=1435852000)
- [Chicago Abandoned Vehicles 311 Calls aggregated by 1 day since July 2, 2015](http://data.numenta.org/chicago-311/Abandoned%20Vehicles/data.html?aggregate=1%20day&since=1435852002)
- [Chicago Graffiti Removal 311 Calls aggregated by 1 day since July 2, 2015](http://data.numenta.org/chicago-311/Graffiti%20Removal/data.html?aggregate=1%20day&since=1435852000)
- [Chicago Tree Debris 311 Calls aggregated by 1 day since July 2, 2015](http://data.numenta.org/chicago-311/Tree%20Debris/data.html?aggregate=1%20day&since=1435852001)
- [Chicago Garbage Cart 311 Calls aggregated by 1 day since July 2, 2015](http://data.numenta.org/chicago-311/Garbage%20Carts/data.html?aggregate=1%20day&since=1435852000)
- [Chicago Pot Holes 311 Calls aggregated by 1 day since July 2, 2015](http://data.numenta.org/chicago-311/Pot%20Holes/data.html?aggregate=1%20day&since=1435852002)

The aggregation duration and and temporal starting and ending points can be manipulated by the `aggregation=<duraction>`, `since=timestamp`, and `until=timestamp` query parameters. See the URLs of the examples above. 

### Going Further

Each geospatial river could be further separated into localized geographical groupings and aggregated within these groupings, which would provide more relevant local analysis. For example, the USGS Earthquake river contains earthquakes from around the planet, but might be more meaningful if split up into continents. Likewise, rivers that contains city-wide data, like chicago-311, portland-911, and sfpd-incidents, could be broken up into geographical groups for "wards", "boroughs", or "villages". 
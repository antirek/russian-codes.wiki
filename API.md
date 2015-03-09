
API
===

**codes.getRegionByTitle(title, callback)**

Get region by title


`````
codes.getRegionByTitle('Республика Крым', function(err, region){
    console.log(region);
});

`````

**codes.getRegionsByType(type, callback)**

Get region by type


`````
codes.getRegionsByType('Республика', function(err, regions){
    console.log(regions);
});

`````

**codes.getRegionTypes**

Get region types

`````
var types = codes.getRegionTypes();

`````

**codes.getRegionByCode**

Find region by code

`````
codes.getRegionByCode('38', function(err, region){
    console.log(region);
});
`````

**codes.getRegions**

Get all regions
`````
codes.getRegions(function(err, regions){
    console.log(regions);
});
`````

**codes.getRegionsByArray**

Get regions by array ids

`````
codes.getRegionsByArray([12,34,45], function(err, regions){
    console.log(regions);
});
`````

**codes.getRegionByISO31662**

Get region by ISO 3166-2 code

`````
codes.getRegionByISO31662('RU-IRK', function(err, region){
    console.log(region);
});
`````

**codes.getCountyByTitle**

Get federal county by title

`````
codes.getCountyByTitle('Сибирский', function(err, county){
    console.log(county);
});
`````

**codes.getCountyByCode**

Get federal county by code

`````
codes.getCountyByCode('1', function(err, county){
    console.log(county);
});
`````

**codes.getCounties**

Get all federal counties

`````
codes.getCounties(function(err, counties){
    console.log(counties);
});
`````

**codes.getRegionsByCountyCode**

Get all regions by federal county code

`````
codes.getRegionsByCountyCode('1', function(err, regions){
    console.log(regions);
});
`````

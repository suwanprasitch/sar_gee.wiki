var aoi = ee.Geometry.Point([98.95654205110542, 18.800369781565575]).buffer(10000);  // Specify the longitude and latitude

// Load Sentinel-1 SAR data
var sentinel1 = ee.ImageCollection('COPERNICUS/S1_GRD')
  .filterBounds(aoi)
  .filterDate('2023-01-01', '2023-01-31')
  .filter(ee.Filter.eq('instrumentMode', 'IW'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'));

// Select the VV polarization and visualize
var imageVV = sentinel1.select('VV').median();

// Visualization parameters
var visParams = {min: -20, max: 0};

Map.centerObject(aoi, 8);
Map.addLayer(imageVV, visParams, 'Sentinel-1 VV');
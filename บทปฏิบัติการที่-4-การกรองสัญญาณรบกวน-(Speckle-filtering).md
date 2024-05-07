```var CMU = ee.FeatureCollection('users/EarthSw/cm_amp');
Map.centerObject(CMU);
Map.addLayer(CMU, {color: 'red'}, 'ขอบเขตอำเภอ');

// Load Sentinel-1 SAR data
var rawSar = ee.ImageCollection('COPERNICUS/S1_GRD')
  .filterBounds(CMU)
  .filterDate('2023-01-01', '2023-01-31')
  .filter(ee.Filter.eq('instrumentMode', 'IW'))
  .select(['VV', 'VH']);

// Apply a refined Lee filter
var filteredSar = rawSar.map(function(image) {
  return image.focal_median(50, 'circle', 'meters').rename(['VV', 'VH']);
});

var visParams = {min: -25, max: 0};
Map.centerObject(CMU, 10);
Map.addLayer(filteredSar.median(), visParams, 'Filtered SAR Image');

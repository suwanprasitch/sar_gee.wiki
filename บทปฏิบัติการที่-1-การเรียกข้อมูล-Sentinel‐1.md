`// Define your area of interest (AOI)
var aoi = ee.Geometry.Point([longitude, latitude]).buffer(10000);  // Update the coordinates accordingly

// Load Sentinel-1 ImageCollection
var s1 = ee.ImageCollection('COPERNICUS/S1_GRD')
    .filterBounds(aoi)
    .filterDate('2020-01-01', '2020-12-31')
    .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
    .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
    .filter(ee.Filter.eq('orbitProperties_pass', 'DESCENDING'))
    .select(['VV', 'VH']);

// Compute the VH/VV ratio
var ratio = s1.map(function(image) {
  return image.select('VH').divide(image.select('VV')).rename('VH_VV_ratio');
});

// Compute median over the ImageCollection
var median = ratio.median();

// Sample the input imagery to get a FeatureCollection of training data
var training = median.sample({
  region: aoi,
  scale: 10,
  numPixels: 5000
});

// Instantiate the clusterer and train it
var classifier = ee.Classifier.smileRandomForest(10).train({
  features: training,
  classProperty: 'landcover',  // Update or adjust the class property based on your actual data
  inputProperties: ['VV', 'VH', 'VH_VV_ratio']
});

// Classify the Image
var classified = median.classify(classifier);

// Add the classified image layer to the map
Map.centerObject(aoi, 10);
Map.addLayer(classified, {min: 0, max: 1, palette: ['00FF00', 'FF0000']}, 'Classification');
`
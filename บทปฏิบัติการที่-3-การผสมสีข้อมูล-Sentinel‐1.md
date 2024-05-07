```

// Get the VV collection.
var collectionVV = ee.ImageCollection('COPERNICUS/S1_GRD')
    .filter(ee.Filter.eq('instrumentMode', 'IW'))
    .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
    .filter(ee.Filter.eq('orbitProperties_pass', 'DESCENDING'))
    .select(['VV']);

// Create a 3 band stack by selecting from different periods (months)
var im1 = ee.Image(collectionVV.filterDate('2021-01-01', '2021-07-06').mean());
var im2 = ee.Image(collectionVV.filterDate('2021-05-01', '2021-07-06').mean());
var im3 = ee.Image(collectionVV.filterDate('2021-06-01', '2021-07-06').mean());


Map.addLayer(im1.addBands(im2).addBands(im3), {min: -25, max: 0}, 'VV stack');

// // Get the VH collection.
// var collectionVH = ee.ImageCollection('COPERNICUS/S1_GRD')
//     .filter(ee.Filter.eq('instrumentMode', 'IW'))
//     .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
//     .select(['VH']);
    
Map.setCenter(98.979263, 18.796143, 12); //เชียงใหม่
// Collection max.  Zoom to Shanghai for an interesting visualization.
// Map.addLayer(collectionVH.max(), {min: -25, max: 0}, 'max value', false);
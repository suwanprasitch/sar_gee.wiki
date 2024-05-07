ในบทปฏิบัติการนี้เราจะมาทดลองผสมสีกับข้อมูล Sentinel-1

```var aoi = ee.Geometry.Point([98.95654205110542, 18.800369781565575]).buffer(10000);  // Define your area of interest

// Load Sentinel-1 SAR data
var s1 = ee.ImageCollection('COPERNICUS/S1_GRD')
    .filterBounds(aoi)
    .filterDate('2023-01-01', '2023-06-30')
    .filter(ee.Filter.eq('instrumentMode', 'IW'))
    .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
    .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
    .filter(ee.Filter.eq('orbitProperties_pass', 'ASCENDING'));

// Compositing the images to reduce noise and enhance features
var composite = s1.median();  // Using median to minimize the impact of outliers/extreme values

// Visualization parameters for VV and VH polarization
var vvParams = {min: -20, max: 0, palette: ['black', 'white']};
var vhParams = {min: -25, max: -5, palette: ['black', 'blue']};

Map.centerObject(aoi, 10);
Map.addLayer(composite.select('VV'), vvParams, 'VV Composite');
Map.addLayer(composite.select('VH'), vhParams, 'VH Composite');

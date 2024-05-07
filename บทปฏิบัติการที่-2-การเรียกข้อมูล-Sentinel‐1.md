ในบทปฏิบัติการนี้เราจะมาทดลองผสมสีกับข้อมูล Sentinel-1

```
var CMU = ee.FeatureCollection('users/EarthSw/cm_amp');
Map.centerObject(CMU);
Map.addLayer(CMU, {color: 'red'}, 'ขอบเขตอำเภอ');

//โหลดข้อมูล Sentinel-1  ภาพที่ 1
var sentinel1 = ee.ImageCollection('COPERNICUS/S1_GRD')
                    .filterDate('2023-06-01', '2023-06-30');
//โหลดข้อมูล Sentinel-1  ภาพที่ 2
var sentinel1_2 = ee.ImageCollection('COPERNICUS/S1_GRD')
                    .filterDate('2022-06-01', '2022-06-30');
//โหลดข้อมูล Sentinel-1  ภาพที่ 3
var sentinel1_3 = ee.ImageCollection('COPERNICUS/S1_GRD')
                    .filterDate('2021-06-01', '2021-06-30');                  
//กรองข้อมูล-1
var vvVhIw = sentinel1
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .filter(ee.Filter.eq('instrumentMode', 'IW'));
//กรองข้อมูล-2
var vvVhIw_2 = sentinel1_2
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .filter(ee.Filter.eq('instrumentMode', 'IW')); 
//กรองข้อมูล-3
var vvVhIw_3 = sentinel1_3
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .filter(ee.Filter.eq('instrumentMode', 'IW')); 

// แยกวงโคจร-1
var vvVhIwAsc = vvVhIw.filter(
  ee.Filter.eq('orbitProperties_pass', 'ASCENDING'));
var vvVhIwDesc = vvVhIw.filter(
  ee.Filter.eq('orbitProperties_pass', 'DESCENDING'));
// แยกวงโคจร-2
var vvVhIwAsc_2 = vvVhIw_2.filter(
  ee.Filter.eq('orbitProperties_pass', 'ASCENDING'));
var vvVhIwDesc_2 = vvVhIw_2.filter(
  ee.Filter.eq('orbitProperties_pass', 'DESCENDING'));
// แยกวงโคจร-3
var vvVhIwAsc_3 = vvVhIw_3.filter(
  ee.Filter.eq('orbitProperties_pass', 'ASCENDING'));
var vvVhIwDesc_3 = vvVhIw_3.filter(
  ee.Filter.eq('orbitProperties_pass', 'DESCENDING'));

// ค่าเฉลี่ยของ VH ascending-1
var vhIwAscMean = vvVhIwAsc.select('VH').mean();
// ค่าเฉลี่ยของ VH ascending-2
var vhIwAscMean_2 = vvVhIwAsc_2.select('VH').mean();
// ค่าเฉลี่ยของ VH ascending-3
var vhIwAscMean_3 = vvVhIwAsc_3.select('VH').mean();


// ค่าเฉลี่ย VH descending-1
var vhIwDescMean = vvVhIwDesc.select('VH').mean();
// ค่าเฉลี่ย VH descending-2
var vhIwDescMean_2 = vvVhIwDesc_2.select('VH').mean();
// ค่าเฉลี่ย VH descending-3
var vhIwDescMean_3 = vvVhIwDesc_3.select('VH').mean();


// ค่าเฉลี่ยต่อภาพ VV-1
var vvIwAscDescMean = vvVhIwAsc.merge(vvVhIwDesc).select('VV').mean();
// ค่าเฉลี่ยต่อภาพ VV-2
var vvIwAscDescMean_2 = vvVhIwAsc_2.merge(vvVhIwDesc_2).select('VV').mean();
// ค่าเฉลี่ยต่อภาพ VV-3
var vvIwAscDescMean_3 = vvVhIwAsc_3.merge(vvVhIwDesc_3).select('VV').mean();

// ค่าเฉลี่ยต่อภาพ VH-1
var vhIwAscDescMean = vvVhIwAsc.merge(vvVhIwDesc).select('VH').mean();
// ค่าเฉลี่ยต่อภาพ VH-2
var vhIwAscDescMean_2 = vvVhIwAsc_2.merge(vvVhIwDesc_2).select('VH').mean();
// ค่าเฉลี่ยต่อภาพ VH-3
var vhIwAscDescMean_3 = vvVhIwAsc_3.merge(vvVhIwDesc_3).select('VH').mean();

// แสดงผล
Map.addLayer(vvIwAscDescMean.clip(CMU), {min: -12, max: -4}, 'vvIwAscDescMean');
Map.addLayer(vvIwAscDescMean_2.clip(CMU), {min: -12, max: -4}, 'vvIwAscDescMean_2');
Map.addLayer(vvIwAscDescMean_3.clip(CMU), {min: -12, max: -4}, 'vvIwAscDescMean_3');

//Add to map
Map.addLayer(vvIwAscDescMean.addBands(vvIwAscDescMean_2).addBands(vvIwAscDescMean_3.clip(CMU)), {min: -12, max: -7}, 'Band composite');

// Map.addLayer(vhIwAscDescMean.clip(CMU), {min: -18, max: -10}, 'vhIwAscDescMean');
// Map.addLayer(vhIwAscMean.clip(CMU), {min: -18, max: -10}, 'vhIwAscMean');
// Map.addLayer(vhIwDescMean.clip(CMU), {min: -18, max: -10}, 'vhIwDescMean');

Export.image.toDrive({image: vvIwAscDescMean, 
    folder:'GEE',
    scale: 30, 
    crs: "EPSG:32647",
    region: CMU
    });


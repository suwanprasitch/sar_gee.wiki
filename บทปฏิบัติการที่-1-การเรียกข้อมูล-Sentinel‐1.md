ในบทปฏิบัติการที่ 1 นี่เราจะมาทดลองเรียกข้อมูล Sentinel-1 โดยใช้ตำแหน่งที่เรากำหนด

```var aoi = ee.Geometry.Point([98.95654205110542, 18.800369781565575]).buffer(10000);  // กำหนด longitude และ latitude ที่ต้องการใช้ดึงภาพ

// โหลดข้อมูล Sentinel-1 SAR โดยกำหนดวันที่ค้นหาระหว่างวันที่ 1-31 มกราคม 2023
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
ในบทปฏิบัติการที่ 1 นี่เราจะมาทดลองเรียกข้อมูล Lansat 8 และทำการเรียกข้อมูลขอบเขตจังหวัดเชียงใหม่ เพื่อใช้ในการตัดข้อมูลภาพในพื้นที่ที่เราสนใจ

```var CM = ee.FeatureCollection('users/EarthSw/Amphoe');
Map.centerObject(CM);
Map.addLayer(CM, {color: 'red'}, 'ขอบเขตอำเภอ');


var LS8 = ee.ImageCollection("LANDSAT/LC08/C01/T1_SR");
//เลือกภาพโดยใช้วันที่กำหนดและขอบเขตที่ต้องการ ในที่นี้ใช้เลือกตามขอบเขตของจังหวัดเชียงใหม่และกำหนดให้ต่อภาพด้วยคำสั่ง mosaic และ clip
var LS_load = LS8.filterDate('2020-01-01','2020-01-30').filterBounds(CM).mosaic().clip(CM);
Map.addLayer(LS_load,{bands:['B4','B3','B2'],min:0,max:3000}, 'LS8 Mosaic');

Export.image.toDrive({image: LS_load, 
    folder:'GEE',
    scale: 30, 
    crs: "EPSG:32647",
    region: CM
    });

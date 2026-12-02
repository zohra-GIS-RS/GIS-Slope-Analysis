// ============================================================
// SLOPE ANALYSIS USING SRTM DEM (Google Earth Engine)
// ============================================================

// 1. Study area boundary (replace with your own asset path)
//var aoi = ee.FeatureCollection('users/yourname/your_asset');
// Or use a rectangle instead:
// var aoi = ee.Geometry.Rectangle([74.0, 35.5, 74.6, 36.0]);

Map.centerObject(aoi, 10);

// 2. Load the SRTM DEM and clip it
var dem = ee.Image('USGS/SRTMGL1_003').select('elevation').clip(aoi);

// 3. Calculate slope in degrees
var slope = ee.Terrain.slope(dem).rename('slope');

// 4. Visualization
Map.addLayer(dem, {min: 1000, max: 5000,
  palette: ['green', 'yellow', 'brown', 'white']}, 'DEM', false);

Map.addLayer(slope, {min: 0, max: 60,
  palette: ['white', 'yellow', 'orange', 'red', 'darkred']}, 'Slope (degrees)');

// 5. Classify slope into 5 classes
var slopeClass = ee.Image(0)
  .where(slope.lt(5), 1)                            // Flat / gentle
  .where(slope.gte(5).and(slope.lt(15)), 2)         // Moderate
  .where(slope.gte(15).and(slope.lt(30)), 3)        // Steep
  .where(slope.gte(30).and(slope.lt(45)), 4)        // Very steep
  .where(slope.gte(45), 5)                          // Extreme
  .clip(aoi)
  .rename('slope_class');

Map.addLayer(slopeClass, {min: 1, max: 5,
  palette: ['#1a9850', '#91cf60', '#fee08b', '#fc8d59', '#d73027']},
  'Slope Classes');

// 6. Slope statistics (min, max, mean, std dev)
var stats = slope.reduceRegion({
  reducer: ee.Reducer.minMax()
    .combine(ee.Reducer.mean(), '', true)
    .combine(ee.Reducer.stdDev(), '', true),
  geometry: aoi.geometry(),
  scale: 30,
  maxPixels: 1e13,
  bestEffort: true
});
print('Slope statistics (degrees):', stats);

// 7. Area of each slope class (square kilometers)
var areaImage = ee.Image.pixelArea().divide(1e6).addBands(slopeClass);
var classArea = areaImage.reduceRegion({
  reducer: ee.Reducer.sum().group({groupField: 1, groupName: 'class'}),
  geometry: aoi.geometry(),
  scale: 30,
  maxPixels: 1e13,
  bestEffort: true
});
print('Area by slope class (km²):', classArea);

// 8. Slope histogram
var histogram = ui.Chart.image.histogram({
  image: slope,
  region: aoi.geometry(),
  scale: 100,
  maxPixels: 1e13
}).setOptions({
  title: 'Slope Distribution',
  hAxis: {title: 'Slope (degrees)'},
  vAxis: {title: 'Pixel count'},
  colors: ['#d73027']
});
print(histogram);

// 9. Legend
var legend = ui.Panel({style: {position: 'bottom-left', padding: '8px 15px'}});
legend.add(ui.Label('Slope Classes', {fontWeight: 'bold'}));
var classes = [
  ['#1a9850', '< 5° Flat / gentle'],
  ['#91cf60', '5–15° Moderate'],
  ['#fee08b', '15–30° Steep'],
  ['#fc8d59', '30–45° Very steep'],
  ['#d73027', '> 45° Extreme']
];
classes.forEach(function(c) {
  legend.add(ui.Panel([
    ui.Label('', {backgroundColor: c[0], padding: '8px', margin: '0 8px 4px 0'}),
    ui.Label(c[1], {margin: '0 0 4px 0'})
  ], ui.Panel.Layout.Flow('horizontal')));
});
Map.add(legend);

// 10. Export results to Google Drive
Export.image.toDrive({
  image: slope,
  description: 'Slope_degrees',
  folder: 'GEE_exports',
  region: aoi.geometry(),
  scale: 30,
  crs: 'EPSG:4326',
  maxPixels: 1e13
});

Export.image.toDrive({
  image: slopeClass.toByte(),
  description: 'Slope_classes',
  folder: 'GEE_exports',
  region: aoi.geometry(),
  scale: 30,
  crs: 'EPSG:4326',
  maxPixels: 1e13
});

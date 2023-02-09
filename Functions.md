#### 下滑時載入更多的處理邏輯 ####

* 示例

```javascript
function scrollContentCanLoadMore(){
}
```


#### 開啟網頁版地圖並顯示路線 ####

* 示例

```javascript
/**
 * 開啟網頁版地圖並顯示路線
 * 
 * @param {String} origin - 起點 (地址)
 * 
 * @param {String} destination - 終點 (地址)
 * 
 * @param {Array} waypoints - 中途經過 (地址)
 * @property {String} waypoints[0] - ()
 * 
 * @return {}
 */
function openWebMapRoute(origin, destination, waypoints){
    var base = 'https://www.google.com/maps/dir/?api=1'
    var origin = `origin=${origin}`;
    var destination = `destination=${destination}`;
    var waypoints = `waypoints=` + waypoints.join('|');
    var finalUrl = `${base}&${origin}&${waypoints}&${destination}`;

    m_open_browser(finalUrl)
}
```
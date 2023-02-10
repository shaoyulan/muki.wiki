#### 下滑時載入更多的處理邏輯 ####

* 示例

```javascript
/**
 * 列表內容是否要載入更多
 * @param {Object} - 捲動的內容
 * @property {HTMLElement} scrollElement - 目標容器 
 * @property {Function} callback - 載入更多callback 
 */
function scrollContentCanLoadMore(scrollElement, callback){
    var scrollElement = $(scrollElement)[0];

    function _check(scrollElement){
        if ( !scrollElement || !$(scrollElement).length ) return;
    
        var isReachEnd = (scrollElement.scrollTop + scrollElement.clientHeight ) - scrollElement.scrollHeight <= scrollElement.clientHeight

        if ( isReachEnd ) {
            if ( 'function' == typeof callback ) {
                callback()
            }
        }
    }

    const check = _.debounce(_check, 300);

    if ( !scrollElement ) return;
    if ( !scrollElement.addEventListener ) return;

    scrollElement.addEventListener('scroll', ()=>{
        check(scrollElement)
    })

    check(scrollElement)

}
```


#### 開啟網頁版地圖並顯示路線 ####

* 示例

```javascript
/**
 * 開啟網頁版地圖並顯示路線
 * 
 * @param {String} origin - 起點 (地址)
 * @param {String} destination - 終點 (地址)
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
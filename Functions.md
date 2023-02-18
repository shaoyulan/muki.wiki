#### 啟用 dragScroll 效果 ####
* 示例
```javascript
/**
 * 啟用 dragScroll 效果
 * @param {HTMLElement} scrollEl 
 * @param {Object} config 
 * @param {Function} config.onMouseUp 
 * @param {Function} config.onMouseDown
 */
export function bindDragScroll(scrollEl, config){
    let isDown = false;
    let startX;
    let scrollLeft;
    
    config = config || {}

    if ( !scrollEl ) return;

    function getData(){
        var scrollableTotal = scrollEl.scrollWidth - scrollEl.clientWidth;
        var scrolledPercent = scrollEl.scrollLeft / scrollableTotal;

        return {
            scrolledPercent
        }
    }

    scrollEl.addEventListener('mousedown', (e) => {
        isDown = true;
        startX = e.pageX - scrollEl.offsetLeft;
        scrollLeft = scrollEl.scrollLeft;

        if ( 'function' == typeof config.onMouseUp ) {
            config.onMouseDown(getData());
        }
    });
    scrollEl.addEventListener('mouseleave', () => {
        isDown = false;
    });
    scrollEl.addEventListener('mouseup', () => {
        isDown = false;
        
        setTimeout(function(){
            if ( !isDown ) {
                scrollEl.classList.remove('dragging');
            }
        }, 1)

        if ( 'function' == typeof config.onMouseUp ) {
            config.onMouseUp(getData());
        }
    });
    scrollEl.addEventListener('mousemove', (e) => {
        if (!isDown) return;

        if ( $(e.target).closest('.dragscroll_enable_select').length ) {
            // 開放游標選擇文字功能
            return
        }

        scrollEl.classList.add('dragging');

        e.preventDefault();
        e.stopPropagation();

        const x = e.pageX - scrollEl.offsetLeft;
        const walk = (x - startX) * 3; //scroll-fast
        scrollEl.scrollLeft = scrollLeft - walk;
    });
}
```

#### 物件轉換為FormData ####

* 示例
```javascript
/**
 * 物件轉換為FormData
 * 
 * @param {*} obj 
 * @param {*} form 
 * @param {*} namespace 
 * @returns 
 * 
 * @see https://stackoverflow.com/a/64873325/20237601
 * @see https://gist.github.com/ghinda/8442a57f22099bdb2e34
 */
function transformToFormData(obj, form, namespace) {
    var fd = form || new FormData();
    var formKey;

    for(var property in obj) {
        if(obj.hasOwnProperty(property)) {

            if(namespace) {
                formKey = namespace + '[' + property + ']';
            } else {
                formKey = property;
            }
            
            // if the property is an object, but not a File,
            // use recursivity.
            if(typeof obj[property] === 'object' && !(obj[property] instanceof File)) {
            
                transformToFormData(obj[property], fd, formKey);
            
            } else {
                // if it's a string or a File object
                fd.append(formKey, obj[property]);
            }
        }
    }

    return fd;
}
```

#### 避免Action瞬間切換的控制 ####

* 示例
```javascript
/**
 * 避免Action瞬間切換的控制
 * @param {Object} config
 * @property {Number} config.startDelay - 開始執行前的delay (default: 600ms)
 * @property {Number} config.waitMinTime - 最少要等候的時間 (default: 600ms)
 * @property {Function} config.onStart
 * @property {Function} config.onStop
 * 
 * @returns {object} 
 */
function useDontFlashActionControl(config){
    
    var dontFlashPromise = '';
    var StartTimeout;

    function start(){
        StartTimeout = setTimeout(function(){
            // onStart
            if ( 'function' === typeof config.onStart ) {
                config.onStart()
            }
    
            // 至少顯示一小段時間，不要閃一下
            dontFlashPromise = new Promise(resolve => {
                setTimeout(()=>{
                    resolve()
                }, config.waitMinTime || 600)
            })
    
        }, config.startDelay || 600)
    }

    function _stop(){
        // onClose
        if ( 'function' === typeof config.onStop ) {
            config.onStop()
        }
    }

    // stop callback
    function stop(){
        clearTimeout(StartTimeout)

        // hide loading
        if ( !dontFlashPromise ) {
            _stop()
        } else {
            dontFlashPromise.then(()=>{
                _stop()
            })
        }
    }

    return {
        start,
        stop
    }
}
```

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
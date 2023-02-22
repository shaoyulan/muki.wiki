#### 前端主動呼叫 ####

#### 通知原生程式，Inapp內的視窗若按X，要返回的app網址 ####

|  調用函數 | 返回 | 說明 |
|  ---- | ----  | ---- |
| _set_back_url(url_link) | 無 | 通知原生程式，Inapp內的視窗若按X，要返回的app網址 |

* 示例

```javascript
function _set_back_url(url_link) {
    if(url_link != ''){
        var config = {
            url_link,
        };
        var $setBackUrl = new SetBackUrl();
        $setBackUrl.action(config);
    }
}
```

#### 通知原生程式，App端JS已經準備就緒 ####

|  調用函數 | 返回 | 說明 |
|  ---- | ----  | ---- |
| appReady() | 無 | 通知原生程式，前端已就緒，可以執行後續呼叫JS的動作(如果有) |

* 示例

```javascript
function appReady(){
   // 固定格式，不用調整
   var config = {
   };
   var $appReady = new AppReady();
   $appReady.action(config);
}
```


#### 原生主動呼叫 ####

#### App由背景狀態進入前景狀態 ####

|  調用函數 | 返回 | 說明 |
|  ---- | ----  | ---- |
| onEnterForeground() | 無 | 進入前景狀態時，原生會呼叫此函數 |

* 示例

```javascript
function onEnterForeground(){
   // 自定義後續邏輯
}
```

#### 通用 ####

#### 開啟網頁版地圖並顯示路線 ####

|  調用函數 | 返回 | 說明 |
|  ---- | ----  | ---- |
| openWebMapRoute() | 無 |  |

* 示例

```javascript
/**
 * 開啟網頁版地圖並顯示路線
 * 
 * @param {String} origin - 起點 (地址)
 * @param {String} destination - 終點 (地址)
 * @param {Array} waypoints - 中途經過 (地址)
 * @property {String} waypoints[0] - (地址)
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

#### Framework7 ####

#### F7 App 路由設定返回網址 ####

|  調用函數 | 返回 | 說明 |
|  ---- | ----  | ---- |
| setBackUrlAndNavigate() | 無 |  |

* 示例

```javascript
/**
 * F7 App 路由設定返回網址
 * @param {String} backUrl - 當返回時的網址
 * @param {String} toUrl -目前要去的網址
 */
export function setBackUrlAndNavigate(backUrl, toUrl){
    f7.view.main.router.updateCurrentUrl(backUrl)

    f7.view.main.router.once('pageAfterIn', function(){
        // 清掉f7前一頁
        f7.view.main.router.removePage($$('.page-previous'))
    })

    f7.view.main.router.navigate(toUrl)
}
```

#### F7 App 生成Picker Vue版本 ####

|  調用函數 | 返回 | 說明 |
|  ---- | ----  | ---- |
| createF7PickerVue() | 無 |  |

* 示例

```javascript
/**
 * 建立F7 picker Vue
 * @param {Object} config 
 * @param {HTMLElement} config.triggerElement - 觸發picker開啟的元素
 * @param {Function} config.onValueSet - (新value被設定的callback) 
 * @param {Object} config.picker - (傳入f7 picker的設定值) 
 * 
 * @returns {ReactiveObject} return
 * @property {Object} return.picker - F7 picker
 * @property {Array} return.value - Reactive Picker Value 
 * @property {Array} return.displayValue - Reactive Picker DisplayValue 
 */
export function createF7PickerVue(config){

    var oriOnValueSet = config.onValueSet || function(){};

    var returnObj = reactive({
        picker:{},
        value:[],
        displayValue:[]
    })

    var finalConfig = {
        ...config,
        onValueSet(picker, value, displayValue){

            returnObj.value = value;
            returnObj.displayValue = displayValue;
            
            oriOnValueSet(picker, value, displayValue)
        }
    }

    var picker = createF7Picker(finalConfig);

    watch(()=> returnObj.value, ()=>{

        // 重設值時，生成新picker
        if ( !returnObj.value || (Array.isArray(returnObj.value) && returnObj.value.length == 0) ){
            if ( picker.initialized ) {
                
                if ( picker.destroy ){
                    picker.destroy()
                }
    
                returnObj.picker = picker = createF7Picker(finalConfig)
            }
        } else {
            picker.setValue(returnObj.value)
        }

    })

    returnObj.pciker = picker;

    return returnObj
}
```

#### F7 App 生成Picker ####

|  調用函數 | 返回 | 說明 |
|  ---- | ----  | ---- |
| createF7Picker() | 無 |  |

* 示例

```javascript
/**
 * 建立F7 picker
 * @param {Object} config 
 * @param {HTMLElement} config.triggerElement - 觸發picker開啟的元素
 * @param {Function} config.onValueSet - (新value被設定的callback) 
 * @param {Object} config.picker - (傳入f7 picker的設定值) 
 * @returns {Object} F7 picker
 */
export function createF7Picker(config){

    // 建立虛擬input
    var vInput = document.createElement('input');
    var f7PickerConfig = config.picker || {};
    var defaultValue = Array.isArray(f7PickerConfig.value) ? f7PickerConfig.value : '';

    f7PickerConfig.inputEl = vInput

    function onValueSet(picker, value, displayValue){
        if ( 'function' === typeof config.onValueSet ) {
            config.onValueSet(picker, value, displayValue)
        }
    }

    function getDisplayValueFromValue(value){
        if (!value) return [];
        if (!Array.isArray(value)) return [];
        if (!f7PickerConfig.cols) return [];
        if (!Array.isArray(f7PickerConfig.cols)) return [];
        if (f7PickerConfig.cols.length !== value.length ) return [];

        return value.map(function(val, idx){
            var resultVal = '';

            f7PickerConfig.cols[idx].values.some(function(colVal, idx){
                if ( colVal == val ){
                    resultVal =  f7PickerConfig.cols[idx].displayValues[idx]
                }
            })

            return resultVal
        })
    }

    var picker = f7.picker.create(f7PickerConfig)

    if ( defaultValue ) {
        onValueSet(picker, defaultValue, getDisplayValueFromValue(defaultValue))
    }

    picker.on('change', function(picker, value, displayValue){
        onValueSet(picker, value, displayValue)
    })

    if ( config.triggerElement ){
        $(config.triggerElement).on('click', function(){
            if ( !picker.destroyed ){
                picker.open()
            }
        })
    }

    return picker
}
```
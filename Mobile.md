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
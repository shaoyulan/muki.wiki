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

## 設定scrollbar style

```SCSS
@mixin scrollbar-style{
    &::-webkit-scrollbar-track{
        border-radius: 3.5px;
        background-color: none;
    }

    &::-webkit-scrollbar{
        width: 3px;
        height: 3px;
        background-color: #F5F5F5;
    }

    &::-webkit-scrollbar-thumb{
        background-color: #999AA4;
        border-radius: 3.5px;
    }
}
```

## 移除chrome autocomplete背景色

```SCSS
// 利用覆蓋白色來移除chrome autocomplete顏色
// 故如果input背景需要是透明的，就會沒有作用
@mixin clear-autocomplete-bg{
    &:-webkit-autofill,
    &:-webkit-autofill:hover,
    &:-webkit-autofill:focus,
    &:-webkit-autofill:active
    {
        -webkit-box-shadow: 0 0 0 40px white inset;
    }
}
```
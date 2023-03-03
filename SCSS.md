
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
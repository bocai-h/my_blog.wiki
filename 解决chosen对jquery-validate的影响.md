## 解决chosen对jquery-validate的影响

对于select元素使用chosen以后,jquery-validate对其的验证就失效了 原因是jquery_validate对hidden的元素不验证

需要进行一些配置 加入对隐藏元素的监听 但是仅限于.chzn-done类  

页面上可以这么配置

`$.validator.setDefaults({ignore: ":hidden:not(.chzn-done)"});`

全局配置

` ignore: ":hidden:not(.chzn-done)", `

此时错误提示消息会错位,我们需要自己调整一下 这段代码可以放在页面上 也可以放到全局配置去

````
   errorPlacement: function(error,element) {
                if (element.is(":hidden")) {
                    element.next().parent().append(error);
                }
                else {
                    error.insertAfter(element);
                }

            }
````

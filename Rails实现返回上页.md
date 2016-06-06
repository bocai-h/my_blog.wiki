## Rails实现返回上页

request.env['HTTP_REFERER'] & request.referer

两种写法获取的结果一致，都是获取的HTTP请求头中的referer中的字段，即请求来源，之后再做跳转

<%= link_to "Back", :back %>

redirect_to :back


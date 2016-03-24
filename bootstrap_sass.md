##bootstrap_sass
1. rails中的asset pipeline默认支持sass，其文件后缀名称是.scss.bootstrap本身是用less来扩张css语法的。
2. bootstrap_sass此gem包的作用是把less翻译成sass
3. 语法的不同，对于less而言，用@variable形式定义变量，而sass是用$variable形式定义变量的
4. 使用bootstrap_sass此gem包需要在rails的application.rb进行配置来和Asset Pipeline兼容
 
 ```
  config.assets.precompile += %w(*.png,*.jpg,*.jpeg,*.gif)
 ```

5. 自定义一个customer.css.scss

 ```
  @import "bootstrap"
 ```
1. ASCII => char

 ` 97.chr #=> a `

2. char => ASCII

 ` a.ord #=> 97 `

3. 字符串 pack/unpack

 ``` 
   [104, 101, 108, 108, 111].pack 'c*' #=> hello
   'hello'.unpack 'c*'  #=> [104, 101, 108, 108, 111]
 ```

4. 有个简单通用的方法
 
``` 
 "中文abc".codepoints  #=> [20013, 25991, 97, 98, 99]
 "中文abc".codepoints.map{|x| x.chr('UTF-8') }.join #=> "中文abc"
```
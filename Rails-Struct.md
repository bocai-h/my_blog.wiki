## Rails Struct

* Struct是一个约定的方式可以绑定一系列的属性组成一个自带相关属性访问方法的类,从而不需要重新去定义一个类.
* Struct class会生成一个包含一些列属性和值的子类,并且该子类自带这些属性的访问方法,与Module#attr_accessor等效
````
 Customer = Struct.new(:name,:address) do 
    def greeting
      "Hello #{name}"
    end
  end

  dave = Customer.new("Dave","123 Main")
  dave.name      #=> "Dave"
  dave.address   #=> "123 Main"
  dave.greetin   #=> "Hello Dave"
````

* 如果没有常量来接受struct对象就会生成一个匿名类
* 可以给struct传递一个类名,这样就会在struct的命名空间下生成了一个子类
````
  #在struct下用名字创建一个structure
  Struct.new("Customer",:name,:address)
  #=> Struct::Customer
  Struct::Customer.new("Dave","123 Main")
  #=> #<struct Struct::Customer name="Dave", address="123 Main">
````
 * 定义类的时候有几个参数就给几个参数,否则会raise an ArgumentError错误
 * 在实例化对象的时候如果参数相同会显示新建的两个对象是想等的

 ````
  Customer = Struct.new(:name, :address, :zip)
  joe   = Customer.new("Joe Smith", "123 Maple, Anytown NC", 12345)
  joejr = Customer.new("Joe Smith", "123 Maple, Anytown NC", 12345)
  jane  = Customer.new("Jane Doe", "456 Elm, Anytown NC", 12345)
  joe == joejr   #=> true
  joe == jane    #=> false
````
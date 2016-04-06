1. 方法隶属于 ActiveSupport::Inflector

2. 示例
 ```
  "egg_and_hams".classify  #=> "EggAndHam"
  
  # 有些情况下单负数可能转换的并不是很正确

  'calculus'.classify     # => "Calculu"

  #constantize
  
  'Module'.constantize     # => Module
  'Test::Unit'.constantize # => Test::Unit

  C = 'outside'
  module M
   C = 'inside'
   C               # => 'inside'
  'C'.constantize # => 'outside', same as ::C
  end
 ```
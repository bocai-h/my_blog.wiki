## Rails default_scope

1. Rails中的default_scope是一种默认的scope，也就是说你不用显示的调用此scope其也会其作用。

 ```ruby
  class Article < ActiveRecord::Base
    default_scope{ where(:published: true)}
  end
 
  #用于查询时
  Article.all #=> SELECT * FROM articles WHERE published = true

  #用于创建
  Article.new.published   #=> true
  Article.create.published #=> true

 #如果使用多个default_scope,那么他们会自动合并为一个
 class Article < ActiveRecord::Base
    default_scope{ where(published: true)}
    default_scope{ where(rating: 'G') }
  end
 
  Article.all # => SELECT * FROM articles WHERE published = true AND rating = 'G'

 #default_scope在继承或者包含关系中可以做更加复杂的事情
 class Article < ActiveRecord::Base
  def self.default_scope
    # Should return a scope, you can call 'super' here etc.
  end
end
 ```
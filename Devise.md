After following this [step](https://github.com/CarlosRoque/paginas/wiki/Routes-And-Controllers)  
If you want to integrate with devise  
Make your app/controller/pages_controller.rb look like this
```ruby
class PagesController < Paginas::PagesController
  before_action :authenticate_user!
end
```
And your app/controller/categories_controller.rb look like this
```ruby
class CategoriesController < Paginas::CategoriesController
  before_action :authenticate_user!
end
```
If you want to make featured and display methods public (and you should),  
Make your app/controller/pages_controller.rb look like this
```ruby
class PagesController < Paginas::PagesController
  before_action :authenticate_user!, only: [:show,:edit,:new,:destroy,:update,:create]
end
```

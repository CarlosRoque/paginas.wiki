Follow the [Rolify and CanCan instructions](https://github.com/CarlosRoque/paginas/wiki/Rolify-and-CanCan) and just make your controllers look like this  
app/controllers/pages_controller.rb
```ruby
class PagesController < Paginas::PagesController
  load_and_authorize_resource class: Paginas::Page
  before_action :authenticate_user!, only: [:show,:edit,:new,:destroy,:update,:create]
end
```
And app/controllers/categories_controller.rb
```ruby
class CategoriesController < Paginas::CategoriesController
  load_and_authorize_resource class: Paginas::Category
  before_action :authenticate_user!
end
```
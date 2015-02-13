After following this [step](https://github.com/CarlosRoque/paginas/wiki/Routes-And-Controllers)  
Make your app/controller/pages_controller.rb look like this
```ruby
class PagesController < Paginas::PagesController
  load_and_authorize_resource class: Paginas::Page
end
```
And your app/controller/categories_controller.rb look like this
```ruby
class CategoriesController < Paginas::CategoriesController
  load_and_authorize_resource class: Paginas::Category
end
```
This lets cancan load and authorize the resources. Now you can add abilities in your Abilities model app/models/ability.rb. You can do something like the following example

```ruby
class Ability
  include CanCan::Ability
  def initialize(user)
    alias_action :featured,:display, :to => :public_view

    user ||= User.new
    can :public_page, Paginas::Page # So we can publish the featured and display actions to the public

    if user.has_role? :admin
      can :manage, Paginas::Page
      can :manage, Paginas::Category
    elsif user.has_role? :staff
      can :read, Paginas::Page
    end
  end
end
```
Regardless of which integration you need (CanCan,Rolify or Devise), you will have to extend paginas controllers and change the way the routes are generated in your routes file

Extending the controllers
--------------------------
Create app/controllers/pages_controller.rb and add the following code
```ruby
class PagesController < Paginas::PagesController
end
```
Create app/controllers/categories_controller.rb and add the following code
```ruby
class CategoriesController < Paginas::CategoriesController
end
```
Routes
-------
Now in your config/routes.rb REMOVE
```ruby
mount Paginas::Engine, at: '/paginas'
```
and add the following
```ruby
resources :categories
resources :pages
get 'featured', to: 'pages#featured'
get 'display/:id', to: 'pages#display', as: 'display'
```
Using the new routes
--------------------
To view the main Pages list you can now go to
```bash
yourappurl/pages
```
To view the main Categories list you can now go to
```bash
yourappurl/categories
```
To view a list of featured pages
```bash
yourappurl/featured
```
To display a page to the world use links of the form
```bash
yourappurl/display/:id
```
Perform a 
```hash
rake routes
```
to view all the route helpers available to you
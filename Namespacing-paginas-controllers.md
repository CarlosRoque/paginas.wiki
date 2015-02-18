If you need to override Paginas controllers to use with Devise, CanCan or any other reason; there might be an instance where Paginas overlap existing controllers. More likely it will be the categories controller since you can have categories for all sorts of things.  
  
Although the fix is very straight forward, there is a lot to do to make it work. I am going to focus on namespacing the Categories controller since that is the one you are more likely to have problems with

Namespacing the Controller
--------------------------
Instead of creating a 
```bash
app/controllers/categories_controller.rb
```
you need to create it inside a folder, i am going to use paginascont as my namespace so in this case we would need to create the following directory structure
```bash
app/controllers/paginascont/categories_controller.rb
```
now your controller will look like this
```ruby
class Paginascont::CategoriesController < Paginas::CategoriesController
... some other code ...
end
```
Overriding the controllers methods
----------------------------------
The next thing we would need to do is to override some of the controller methods. This is due to the fact that some actions redirect using routing methods that will no longer exist or that point to the controller that you are trying to avoid conflicts with.  
  
so your controller will look like this:  
```ruby
class Paginascont::CategoriesController < Paginas::CategoriesController
  #... some other code ...
def index
    @categories = Paginas::Category.page(params[:page]).per(10)
  end
  def create
      @category = Paginas::Category.new(category_params)
      if @category.save
        redirect_to paginascats_category_url(@category.id), notice: 'Category was successfully created.'
      else
        render :new
      end
    end
    def update
      if @category.update(category_params)
        redirect_to paginascats_category_url(@category.id), notice: 'Category was successfully updated.'
      else
        render :edit
      end
    end
    def destroy
      @category.destroy
      redirect_to paginascats_categories_url, notice: 'Category was successfully destroyed.'
    end
end
```
Namespacing the Routes
----------------------
Finally, all we need to do is namespace the routes and change some helper methods in our views

in config/routes.rb we add 
```ruby
  namespace :paginascont do
    resources :categories
  end
```
I assume that if you are doing this much customizing you are already customizing Paginas views, if you are not then follow this steps [Customizing the Views](https://github.com/CarlosRoque/paginas/wiki/Customizing-the-views). You will need to change all the route helpers to include the new namespace  

The form will need to be changed to 
```ruby
form_for([:paginascont,@category])
```
Any other methods will need to be prefixed with paginascont_, for example
```ruby
categories_path 
# Becomes
paginascont_categories_path

edit_category_path 
# Becomes 
edit_paginascont_categories_path

category_path @category
# Becomes
paginascont_category_path @category
```
You can always run 
```bash
rake routes
```
to see all your new paths
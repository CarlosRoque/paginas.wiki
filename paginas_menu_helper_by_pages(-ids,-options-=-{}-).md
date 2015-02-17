this helper method generates the markup for links to the pages passed in a hash  
paginas_menu_helper_by_pages( ids, options = {} )  
  
Usage
-----
```ruby
ids = {"Page" => 1, "Another Page" => 2}
links = paginas_menu_helper_by_pages ids
```
This will output 
```html
<a href="/preview/1">Page</a> | <a href="/preview/2">Another Page</a>
```
### Available Options
you can also pass an options hash to modify the output.  
For example you can do the following
```ruby
ids = {"Page" => 1, "Another Page" => 2}
options = {:item_style => '<li class="[active]">[link]</li>',
    :item_separator => "",
    :active_class => 'active',
    :group_style => "<ul>[items]</ul>" }
links = paginas_menu_helper_by_pages ids, options
```
This will generate 
```html
<ul><li class=""><a href="/preview/1">Page</a></li><li class=""><a href="/preview/2">Another Page</a></li></ul>
```
when visiting 'Page', its class="" will turn to  class="active" 
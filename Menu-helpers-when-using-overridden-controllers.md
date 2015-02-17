If you are overriding paginas controllers, for example to be used with canCan and Devise. You will need to tell the menu helpers what the new controller names are.  
This can easily be done by passing the new controller name in the options hash. Like so:
```ruby
options = {:item_style => '<li class="[active]">[link]</li>',
    :item_separator => "",
    :active_class => 'active',
    :group_style => "<ul>[items]</ul>",
    :controller=> 'pages'
}
```
If you are overriding paginas controllers, for example to be used with canCan and Devise. You will need to tell the menu helpers what the new controller names are.  This is only necessary if you are getting errors when using the menu helper.  
This can easily be done by passing the new controller name in the options hash. Like so:
```ruby
options = {:controller=> 'pages'}
```
This is only necessary if you intend to use
```ruby
:active_class => 'active'
```
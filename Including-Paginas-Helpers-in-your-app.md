As of version 0.2.3 in order to use the menu helpers everywhere in your application, you need to add the following line to your app/controllers/application_controller.rb

```ruby
class ApplicationController < ActionController::Base
  helper Paginas::ApplicationHelper

end
```

> Before, I was including the helpers automatically from within Paginas but due to some problems when testing an app in development mode, I decided it was best to have the user explicitly include the helpers
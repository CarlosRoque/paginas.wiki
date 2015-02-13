If you are using turbolinks, you will notice that sometimes TinyMCE doesn't show. To work around this problem add this to your app/assets/application.js
```js
$(document).on('page:receive',function(){tinymce.remove()});
```
I used the instructions from this issue [GitHub](https://github.com/spohlenz/tinymce-rails/issues/145#issuecomment-49307568)  

**EDIT:** this shouldn't be an issue as of version 0.2.0

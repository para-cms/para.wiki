You can customize the way the admin panel behaves with the following :

## Admin title

In the config initializer, just add : 

```ruby
config.admin_title = "Your admin title"
```
## Adding Javascripts and Stylesheets

Para allows you to add javascripts and stylesheets to be requiered at the end of
the admin.js and admin.css files.

Those files are required with the asset pipeline, so you can add requires inside, create your own directory structure, and require it in the right file. This allows you to require external scripts and stylesheets, from other gems for example.

### Javascript

To add scripts loaded in the main `admin.js` file, create a file at `app/assets/javascripts/admin/app.(js|coffee)` and put your scripts inside.

### Stylesheets

To add stylesheets loaded in the main `admin.css` file, create a file at `app/assets/stylesheets/admin/app.(css|scss|sass)` and put your styles inside.

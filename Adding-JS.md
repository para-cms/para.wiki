# Create `app.coffee` file

Create `app.coffee` file 

```
app/assets/javascript/admin/app.coffee`
```

# Add CoffeeScript or Javascript

Para uses Turbolinks, so you'd want to bind to `page:change` event instead of document `load`

``` coffeescript
$(document).on 'page:change', ->
  alert('go for JS')`
```

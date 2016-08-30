Para comes without general purpose components to create simple forms and CRUDs, and allows to create your own components.

## Basic components

These are the basic components :

- The `:crud` component, which allows to display a simple table / form CRUD structure for a given model. Useful for most of the user-facing models of your app.
- The `:singleton_resource` components, which creates a simple form for a single instance of a given model. Useful for configuration interfaces and other models which may be easily edited as a single form instead of having a single instance in a table and using a `:crud` component.

Most of the time, a combination of those two components, with the other [customization capacities of Para](https://github.com/para-cms/para/wiki#customization) will be enough to cover your needs.

If you need to create a special component, from scratch or inheriting from existing components functionality, you can build your own components, as described below.

## Custom components

### Extending the `:crud` component

If you only need to add functionnality to a specific `:crud` component, you can override the controller used by your component to access your data.

Most of the time, you'll want that controller to keep existing code and add some features to it.

This can be acomplished by creating a controller inheriting from the `Para::Admin::CrudResourcesController`, adding missing routes and forcing it to be used by your component in your `config/components.rb` file.

**Example** : 

First, we create the target controller where we'll put out features in :

```ruby
# app/controllers/admin/widgets_controller.rb
module Admin
  class WidgetsController < Para::Admin::CrudResourcesController
    # Override an existing action
    def index
      super
      @resources = @resources.where(trashed: false)
    end

    # Custom action
    def activate
      resource.activate!
    end
  end
end
```

We then add an endpoint in our routes that'll allow accessing that controller :

```ruby
# config/routes.rb
namespace :admin do
  crud_component controller: 'widgets' do
    member do
      post :activate
    end
  end
end
```

Finally, we configure our component to tell it to use that controller to manage its resources :

```ruby
# config/components.rb
component :widgets, :crud, controller: 'widgets'
```
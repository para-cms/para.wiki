**Para** can be installed in 5 minutes, going through the following steps :

## 1. Install the gem

For now, only the Bundler installation is possible, since there's no released gem on RubyGems.

Add the following line to the Gemfile

```ruby
gem 'para', github: 'para-cms/para'
```

Then run :

```bash
bundle install
```

## 2. Setting up the engine

Setting up Para is easy. Run this command to generate all needed files

```bash
rails g para:install
```

This will do the following

  * Create a configuration initializer at : `config/initializers/para.rb`
  * Copy the needed migrations
  * Add the required gems if they're not already in the Gemfile, and optionally run their `:install` generator in you app. See gems list in the section "Gems added to the Gemfile"
  * Create a default admin user
  * Mount the para engine

### Warning : Ensuring root_path is defined

Please note that you should add a `root` path to your routes.rb, in the form
of :

```ruby
root to: 'home#index'
```

If you don't, you'll get errors when trying to access the admin panel.

### Gems added to your Gemfile

* [Devise](https://github.com/plataformatec/devise) : Authentication of admin users
* [CanCan](https://github.com/CanCanCommunity/cancancan) : Authorizations depending on admin roles (Note : uses the `Cancancan` fork)
* [Rolify](https://github.com/RolifyCommunity/rolify) : Admins roles management
* [Active Decorator](https://github.com/amatsuda/active_decorator) : For adding helper methods to models without including them in models
* [Simple Form](https://github.com/plataformatec/simple_form) : Form builder
* [Simple Form Extension](https://github.com/glyph-fr/simple_form_extension) : Additional fields for Simple Form
* [Ransack](https://github.com/activerecord-hackery/ransack) : Search DSL
* [Paperclip](https://github.com/thoughtbot/paperclip) : File and images uploads
* [Friendly Id](https://github.com/norman/friendly_id) : Pretty URLs with model slugs instead of plain ids
* [Kaminari](https://github.com/amatsuda/kaminari) : Pagination

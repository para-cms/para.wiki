Para gives the ability to easily create exports from your Crud components.

This involves a few steps and allows for maximum flexibility on how you process your data :

1. Configure which component you want to allow exporting from
2. Create and configure the exporter

## Exporting to CSV

For the demonstration, we'll create an export of the users in CSV format.

### 1. Configure the component

Inside your `config/components.rb` :

```ruby
# We declare the export here : User model and CSV format
component :users, :crud, model_type: 'User',
                         export: [{ model: 'User', formats: [:csv] }]
```

In our users component main page, we'l get a button to export to CSV

### 2. Create and configure the exporter

Generate the exporter from the command line :

```bash
rails generate para:exporter user csv
```

An exporter file will be created at : `app/exporters/csv/users_exporter.rb`

> **Note** : If this is your first exporter, since the `app/exporters` folder has just been created, you'll need to reboot your rails server for the `exporters` folder to be added to your autoload paths.

Then configure the exporter at `app/exporters/csv/users_exporter.rb` :

```ruby
module Csv
  class UsersExporter < Para::Exporter::Csv
    # Set model to export here
    exports 'User'

    # Define the export file name, here it'll be : "users-export.csv"
    def name
      'users-export'
    end

    private
    
    # Define which fields to export in your CSV
    def fields
      [:id, :name, :email, :created_at]
    end
  end
end
```

Note that the exporter automatically inherits from the `Para::Exporter::Csv` parent class. This allows to easily create Excel-compatible CSVs defining only the file name and the fields to export.

If you need more flexibility for your export, you'll need to inherit from `Para::Exporter::Base`, define the `#render` and `#extension` methods.

```ruby
module Csv
  class UsersExporter < Para::Exporter::Base
    exports 'User'

    def name
      'users-export'
    end

    def extension
      'csv'
    end

    # Add your custom CSV exporting logic here
    def render
      CSV.generate do |csv|
        # ...
      end
    end
  end
end
```

## Exporting to other formats

To export to other formats, you can use the same generator, with the desired format.

For example, if you want to export your users in JSON format :

```bash
rails generate para:exporter user json
``` 

You'll then configure the file in `app/exporters/json/users_exporter.rb` : 

```ruby
module Csv
  class UsersExporter < Para::Exporter::Base
    exports 'User'

    def name
      'users'
    end
    
    def mime_type
      'application/json'
    end

    def extension
      'json'
    end
    
    # Define your custom JSON exporting logic here
    def render
      resources.as_json(only: [:id, :name, :email, :created_at]).to_json
    end
  end
end
```

# How to set up admin for a model with tree behavior ?

Your model needs to include the following pieces of code

```ruby
class MyTreeModel < ActiveRecord::Base
  acts_as_tree
  class_attribute :max_depth

  scope :ordered, -> { order(position: asc) }

  def self.max_depth
    # return an integer
  end
end
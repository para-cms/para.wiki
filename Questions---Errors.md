## "Too many open files" in forms

This is due to a limit in Rack that you can override this way :

```ruby
Rack::Utils.multipart_part_limit = 0
```
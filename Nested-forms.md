**Para** allows you to create nested forms through its nested fields feature.

## Nested form fields

When you have a nested model, using `accepts_nested_attributes_for`, Para will automatically
allow you to add / edit and delete thos nested resources withing the parent form

If you want to override the nested form behavior, you can generate the fields
with :

```bash
rails g para:nested_fields <your_model_name>
```

You can pass `--container` or `-c` option to generate the container partial **used for nested many relations** to customize collapsed panels, reordering handles, etc.
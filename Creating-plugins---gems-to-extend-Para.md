These are notes for a future wiki entry.

## Plugins API :

- Use the `para-gem_name` format
- Make it a Rails engine (to Rails autoloading to work), without isolating the namespace
- Add a `#config` method to the base module (`Para::GemName`)
- Add a `Para::GemName::Routes` module to define pluggable routes
- Add a `Para::GemName.config.javascript_includes` to include javascript assets to the base `admin.js` file loaded by para
- List hooks available
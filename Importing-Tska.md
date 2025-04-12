# How to import tska into my project
A lot of people struggle with this step although it is quite straight forward so here's how to:

1. Open your `metadata.json`
2. Find the `requires` entry or create it: `"requires": []`
3. Add `tska` into it: `"requires": ["tska"]`
4. Enjoy

## This is how your `metadata.json` should look like
```json
{
  "name": "ExampleModule",
  "creator": "YourNameHere",
  "description": "Our first module!",
  "version": "1.0.0",
  "entry": "index.js",
  "requires": ["tska"]
}
```

# Why is this important
This is important so your users (people who will use your module) don't need to manually import the module (`tska`) since [ChatTriggers](https://chattriggers.com/) will do it by itself on `/ct load` (or module import)
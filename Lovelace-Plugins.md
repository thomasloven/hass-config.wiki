The Lovelace interface can be extended with custom cards, entities, rows and various plugins.

# Installing a plugin

For most plugins, the process is as follows.

### 1: Read the docs
Be sure to read the documentation of the plugin you are interested in. The process of installing it might be totally different from what I'm describing below.

### 2: Download the plugin.
Most plugins are distributed as a single `.js` file, e.g. `card-modder.js`.

Make sure you get the Raw version if downloading from Github.
![Get Raw file](https://user-images.githubusercontent.com/1299821/51411015-92803280-1b66-11e9-832f-bdc525f650da.png)

Place the file somewhere in `<home assistant config>/www/` e.g. `/config/www/plugins/card-modder.js` or `~/.homeassistant/www/card-modder.js`.

If `www/` doesn't exist, you should create it *and then restart Home Assistant.*

> Note: If you're comfortable with git, the easiest way to do this is to just navigate to `www/` and run
> ```bash
> git clone https://github.com/thomasloven/lovelace-card-modder
> ```

### 3: Import the plugin in your lovelace config
If you are using [Lovelace YAML Mode](https://www.home-assistant.io/lovelace/yaml-mode/) add a `resources:` section to your `ui-lovelace.yaml`.

E.g.
```yaml
tile: My awesome Lovelace config
resources:
  - url: /local/plugins/card-modder.js?v=1
    type: js
views:
  ...
```

The `url` is the path to your downloaded file. Replace `<config directory>/www/` with `/local/`.

Adding `?v=1` will help you if you ever update the plugin. More on this later.

`type` is usually either `js` or `module`. Check the documentation for the plugin to be sure.

### 4: Use the plugin

Here I can't help you. Read the documentation to find out how the plugin is used.
# THIS LIST IS DEPRECATED

You can find all my plugins in [HACS](https://hacs.xyz) under "Frontend" or "Integrations".

They are also all here: https://github.com/thomasloven

<!--

This is a listing of my plugins for Home Assistant in general and the Lovelace frontend in particular.

General instructions for how to install, use and debug lovelace plugins can be found [here](https://github.com/thomasloven/hass-config/wiki/Lovelace-Plugins).

# Contents
- [card-tools](#card-tools)

[Cards](#cards)
- [more-info-card](#more-info-card)
- [theme-maker](#theme-maker)

[Entity rows](#entity-rows)
- [slider-entity-row](#slider-entity-row)
- [fold-entity-row](#fold-entity-row)
- [toggle-lock-entity-row](#toggle-lock-entity-row)
- [dummy-entity-row](#dummy-entity-row)

[Mods](#mods)
- [card-mod](#card-mod)
- [markdown-mod](#markdown-mod)

[Utilities](#utilities)
- [popup-card](#popup-card)
- [auto-entities](#auto-entities)
- [state-switch](#state-switch)
- [layout-card](#layout-card)
- [gap-card](#gap-card)


[Other](#other)
- [browser-commander](#browser-commander)
- [lovelace-player](#lovelace-player)
- [fullykiosk](#fullykiosk)
- [card-loader](#card-loader)
- [hass-fontawesome](#hass-fontawesome)

[If you run into problems](#if-you-run-into-problems)

---
# [card-tools](https://github.com/thomasloven/lovelace-card-tools)
`Card-tools` is a library of useful functions for custom card developers. It helps doing things such as creating cards or entity rows, get access to the LitElement base class, get information about the system or lovelace configuration, render templates etc.

**Many of my cards depend on `card-tools` (for now), and you should make sure it's installed and kept up to date.**


# Cards
## [more-info-card](https://github.com/thomasloven/lovelace-more-info-card)
`More-info-card` takes the more-info dialog of an entity, and places it in a card in your lovelace view. This can actually be useful inside a [popup-card](#popup-card).

## [theme-maker](https://github.com/thomasloven/lovelace-theme-maker)
`Theme-maker` is a card which helps you design and try out home-assistant themes with live preview.

# Entity rows
Entity rows are meant to be used in an [entities card](https://www.home-assistant.io/lovelace/entities/)

## [slider-entity-row](https://github.com/thomasloven/lovelace-slider-entity-row)
This plugin can be used to add a slider to certain rows in an entities card. Currently it supports adding sliders for `light`, `media_player`, `cover`, `fan`, `input_number` (more customizable than the default) and`input_select`.

## [fold-entity-row](https://github.com/thomasloven/lovelace-fold-entity-row)
`Fold-entity-row` adds a collapsible group of entities to an entities card. Useful for keeping switches close, but out of sight.

## [toggle-lock-entity-row](https://github.com/thomasloven/lovelace-toggle-lock-entity-row)
`Toggle-lock-entity-row` can help you avoid accidentally toggling an entity by making you click it twice.

## [dummy-entity-row](https://github.com/thomasloven/lovelace-dummy-entity-row)
`Dummy-entity-row` is a normal entity row, except it has no controls. No toggles, no buttons, no values. Just the icon and name. Probably most useful as a header for [fold-entity-row](#fold-entity-row)

# Mods
Mods are not quite cards, but rather plugins that changes the behavior of other elements - such as built-in cards or lovelace itself

## [card-mod](https://github.com/thomasloven/lovelace-card-mod)
`Card-mod` adds a `style:` property to *any* lovelace card (built-in or custom) which contains a `ha-card` element (which is most of them). The `style` property can be used to change the looks of the card using CSS. It can also be used to animate cards or mane their looks change dynamically based on e.g. the state of an entity.

## [markdown-mod](https://github.com/thomasloven/lovelace-markdown-mod)
`Markdown-mod` changes the [markdown](https://www.home-assistant.io/lovelace/markdown/) card to enable inserting icons in the text and change the contents dynamically based on e.g. the state of an entity.

# Utilities

## [popup-card](https://github.com/thomasloven/lovelace-popup-card)
`Popup-card` lets you replace the `more-info` dialog that normally pops up when you click e.g. an entity in an `entities` card with a card of your own design.

## [auto-entities](https://github.com/thomasloven/lovelace-auto-entities)
Automatically populate a card with entities based on a number of filters. This can e.g. make a `glance` card which shows all the lights which are turned on, or an `entities` cards which lists all the things with low battery, or every light which is currently set to a red-ish hue.

## [state-switch](https://github.com/thomasloven/lovelace-state-switch)
`State-switch` works a bit like [`conditional`](https://www.home-assistant.io/lovelace/conditional/) but is much more powerful and supports several cases. It can replace cards based on e.g. the state of an entity, the current user or which device you are viewing the interface from.

## [layout-card](https://github.com/thomasloven/lovelace-layout-card)
`Layout-card` gives you more control of where your cards end up on screen. In the simplest configuration, you shouldn't see any difference. But then there are lots of configuration options.

## [gap-card](https://github.com/thomasloven/lovelace-gap-card)
`Gap-card` is the perfect companion to `layout-card`. In short (and long), it's *nothing*. Just an empty space.

# Other

## [browser-commander](https://github.com/thomasloven/lovelace-browser-commander)
`Browser-commander` allows you a bit of controll over any browser currently viewing your lovelace configuration *from the backend*. You can e.g. use it to pop up a camera feed on your living room dashboard when someone rings the doorbell, or show a message on all screens when it's bedtime.

## [lovelace-player](https://github.com/thomasloven/lovelace-player)
`Lovelace-player` can turn any browser that's currently viewing your lovelace interface into a [`media_player`](https://www.home-assistant.io/components/media_player/) capable of e.g. receiving TTS messages. Might be useful for a dashboard tablet.

## [fullykiosk](https://github.com/thomasloven/lovelace-fullykiosk)
The Android app [Fully Kiosk Browser](https://www.ozerov.de/fully-kiosk-browser/) is very useful for Home Automation dashboards, due to a number of functions other browsers don't have (and *shouldn't* have - they are abhorrable from a security perspective). This plugin helps Home Assistant take advantage of them.

## [card-loader](https://github.com/thomasloven/lovelace-card-loader)
In a recent update, the way lovelace loads custom cards changed, and this caused trouble with a few custom cards which in turn load other custom cards. `card-loader` was made as a way of avoiding those problems. Since then all cards that *I* know had that problem have been fixed, and shouldn't need `card-loader` anymore.

## [hass-fontawesome](https://github.com/thomasloven/hass-fontawesome)
This isn't a lovelace plugin, but a Home Assistant plugin. It allows you to use icons from the [FontAwesome](https://fontawesome.com/) iconset as well as the default [Material Design Icons](https://materialdesignicons.com).


# If you run into problems
If you need help installing and getting things to work, start by reading [this guide](https://github.com/thomasloven/hass-config/wiki/Lovelace-Plugins).

If something suddenly stops working, start by reading [this guide](https://github.com/thomasloven/hass-config/wiki/Lovelace-Plugins).

If you don't know how to use a plugin or have questions about their capabilities, try asking in [the forums](https://community.home-assistant.io) or the [Home Assistant Discord Chat Server](https://discord.gg/c5DvZ4e).

For feature requests, raise an issue on the relevant github repository.

For bug reports, raise a github issue on the relevant repository.  
Since the guide linked twice above clearly tells you to make sure you have the latest version of everything involved (Home Assistant, plugin, card-tools) before reporting a bug, I won't tell you again to do so first.

Please note that a propper bug report should contain the following:

- Relevant information about your setup
- What you were trying to do
- How you were trying to do it
- What you expected to happen (bonus points if you add *why* you expected that to happen)
- What happened instead
- What other things you have tried in order to fix it
- Relevant screenshots

I'm just one guy, and I have a full time job and a family. Issues not complying with this may be deemed unworthy of what little time I have, and closed without comment.

-->

---
<a href="https://www.buymeacoffee.com/uqD6KHCdJ" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/white_img.png" alt="Buy Me A Coffee" style="height: auto !important;width: auto !important;" ></a>

**About the coffee button:** I got a buymecoffee account because people kept asking me for a way to show their appreciation for the work I put into my plugins and giving support (I used to jokingly tell them to throw me a bitcoin or two, but that got old fast).  
I do this stuff *only* because I *like* doing it, and I do it for free.  
If you don't want to pay anything; don't, and don't feel bad about it - I won't.  
Any money I *do* get goes straight to sponsoring my [Home Assistant Cloud](https://www.nabucasa.com/) subscription, which supports the development of Home Assistant.
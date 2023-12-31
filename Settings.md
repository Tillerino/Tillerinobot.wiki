There are only a few settings at the moment, but here's the general principle:

* `!view [option]` shows the current setting of the [option] property.
* `!set [option] [value]` changes the option [property] to the [value] setting.

## Language

Controls all text that Tillerinobot sends.

* `Default` is the default English language.
* `Tsundere` is an english tsundere module written by [electrolytes](https://osu.ppy.sh/u/1211167)
* There are many more [[translations]]!

## Welcome

Controls the welcome message which donators receive. It can be set to `on` or `off`.

## Default

Controls the default recommendations settings.
These are the settings which are applied if no settings are given after the `!r` command.
Put whatever you would after the `!r` command, e.g. `!set default dt`.
This will cause every subsequent, plain `!r` command to behave like `!r dt`.

## Examples

* `!set Language Tsundere` switches to tsundere text.
* `!set Welcome off` switches off the welcome message (donators only).
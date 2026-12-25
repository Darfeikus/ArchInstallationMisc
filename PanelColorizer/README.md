# Panel Colorizer: show panels on Super+D

Patch for the [Panel Colorizer](https://github.com/luisbocanegra/plasma-panel-colorizer) widget, made against 2.6.1 on Plasma 6.8.

If preset auto-loading hides your panels when an app is fullscreen, this brings them back while Peek at Desktop (Super+D) is active, and hides them again when it ends.

## Apply

Reapply after each widget update:

```sh
patch -d ~/.local/share/plasma/plasmoids/luisbocanegra.panel.colorizer/contents/ui -p1 < show-desktop.patch
systemctl --user restart plasma-plasmashell
```

## Undo

Run the same `patch` command with `-R`, then restart plasmashell.

# rune-dux

Dank Material Shell for Rune: part of the toolkits for the [Rune](https://github.com/anomalyco/rune) UI framework.

Apps that look like Dank Material Shell, the shell of the Niri desktop, draws them.

## An app

```rust
use rune_dux::rune::El;
use rune_dux::rune_desktop::{App, Build};
use rune_dux::{Button, page};

struct Lamp { on: bool }

impl App for Lamp {
    fn view(&self, b: &mut Build<'_, Self>) -> El {
        let label = if self.on { "Turn off" } else { "Turn on" };
        let button = Button::new("lamp", label).on_press(|s: &mut Lamp, _| s.on = !s.on);
        let button = button.build(b);
        page(b).child(button)
    }
}
```

`cargo run --example dux-gallery` shows the widgets.

## Use it

Rune has no releases yet, so this isn't on crates.io. Depend on it by git revision, and take the same
Rune revision as `Cargo.toml` here. It needs Rust 1.99.

## The other toolkits

| Desktop | Toolkit |
|---|---|
| GNOME | [rune-adwaita](https://github.com/hanthor/rune-adwaita) |
| KDE Plasma | [rune-plasma](https://github.com/hanthor/rune-plasma) |
| COSMIC | [rune-libcosmic](https://github.com/hanthor/rune-libcosmic) |
| Niri | this one |
| Xfce | [rune-xfce](https://github.com/hanthor/rune-xfce) |
| Pantheon | [rune-pantheon](https://github.com/hanthor/rune-pantheon) |
| Shared by all | [rune-desktop](https://github.com/hanthor/rune-desktop) |

This was `crates/rune-dux` in rune-adwaita, and its history came along.

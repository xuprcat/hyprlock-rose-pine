<p align="center">
    <img src="https://github.com/rose-pine/rose-pine-theme/raw/main/assets/icon.png" width="80" />
    <h2 align="center">Rosé Pine for hyprlock</h2>
</p>

<p align="center">All natural pine, faux fur and a bit of soho vibes for the classy minimalist</p>

## Usage

1. Copy the themes from `dist/` to `.config/hypr/`
2. Optionally, copy the included `hyprlock.conf` to `.config/hypr/`
3. Import your desired variant at the top of `hyprlock.conf`:
    ```conf
    source = $HOME/.config/hypr/rose-pine.conf
    # source = $HOME/.config/hypr/rose-pine-moon.conf
    # source = $HOME/.config/hypr/rose-pine-dawn.conf
    ```

You now have access to the Rosé Pine palette, for example:

```conf
background {
  color = rgb($base)
}
```

## Gallery

### Rosé Pine

<img width="256" alt="Rosé Pine with hyprlock" src="rose-pine.png" />

### Rosé Pine Moon

<img width="256" alt="Rosé Pine with hyprlock" src="rose-pine-moon.png" />

### Rosé Pine Dawn

<img width="256" alt="Rosé Pine with hyprlock" src="rose-pine-dawn.png" />

## Thanks to

- [xuprcat](https://github.com/xuprcat)

<!-- BLOOM_BUILD_START -->
This theme was built using [bloom](https://github.com/rose-pine/rose-pine-bloom):

```sh
bloom build template.conf --output dist --prefix % --format hex --plain
```
<!-- BLOOM_BUILD_END -->

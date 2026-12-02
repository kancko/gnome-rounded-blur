## GNOME Rounded Blur

A standalone library providing `Blur.BlurEffect` with corner radius support for GNOME Shell extensions. Basically it's
just copy of [ShellBlurEffect](https://gitlab.gnome.org/GNOME/gnome-shell/-/blob/main/src/shell-blur-effect.c) with
corner mask and different gir namespace (`Blur`).

[![CI](https://github.com/brgjr10/gnome-rounded-blur/actions/workflows/ci.yml/badge.svg)](https://github.com/brgjr10/gnome-rounded-blur/actions/workflows/ci.yml)
[![Release](https://github.com/brgjr10/gnome-rounded-blur/actions/workflows/ci.yml/badge.svg?event=release)](https://github.com/brgjr10/gnome-rounded-blur/releases)

## Build & install 

### From source

```bash
cd gnome-rounded-blur
meson setup build
meson compile -C build
sudo meson install -C build
```

### Arch

```bash
yay -S gnome-rounded-blur
```

### Usage in GNOME Shell Extensions

After installation, you can use the library in your extension:

```javascript
import GObject from 'gi://GObject';
import Blur from 'gi://Blur';

const MyBlurEffect = GObject.registerClass({
    GTypeName: "MyBlurEffect"
}, class MyBlurEffect extends Blur.BlurEffect {
    constructor(params) {
        super({
            mode: Blur.BlurMode.BACKGROUND,
            radius: 30,
            brightness: 0.6,
            corner_radius: 14,  // From here you can set corner radius for blur
            ...params
        });
    }
});
```

## CI/CD Pipeline

This project uses GitHub Actions for continuous integration and deployment:

- **Lint**: Runs clang-tidy and cppcheck on every push and PR
- **Build**: Compiles the project with Meson and runs tests
- **Release**: Automatically creates releases with artifacts when a version tag is pushed (e.g., `v1.0.0`)

To create a release:
```bash
git tag v1.0.0
git push origin v1.0.0
```

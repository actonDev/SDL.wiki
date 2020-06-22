# The fork
Rationale:
Wanted to enable gl context in windows created with `SDL_CreateWindowFrom`. While with the upstream it works in windows, in linux it doesn't.

See https://github.com/actonDev/SDL/compare/release-2.0.12...actonDev:feature/X11-CreateWindowFrom-OPENGL fro the actual code changes

https://github.com/actonDev/SDL/compare/release-2.0.12...actonDev:feature/X11-CreateWindowFrom+meson for the changes INCLUDING the meson build. The meson definitions are from https://github.com/mesonbuild/sdl2/tree/2.0.3


Usage with meson:

```
[wrap-git]
 url = https://github.com/actonDev/SDL.git
 revision = feature/X11-CreateWindowFrom+meson
 depth = 1
```
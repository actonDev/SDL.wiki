# The fork
Rationale:
Wanted to enable gl context in windows created with `SDL_CreateWindowFrom`. While with the upstream it works in windows, in linux it doesn't.

https://github.com/actonDev/SDL/compare/release-2.0.3...feature/2.0.3-x11-createWindowFrom for the changes INCLUDING the meson build. The meson definitions are from https://github.com/mesonbuild/sdl2/tree/2.0.3


Usage with meson:

```
[wrap-git]
 url = https://github.com/actonDev/SDL.git
 revision = feature/2.0.3-x11-createWindowFrom
 depth = 1
```

# Notes
Started with release 2.0.12 but there were many changes and the meson build wouldn't work out of the box. So I switched to `2.0.3`.

However, the initial branch contains the only relevant `c` changes:

See https://github.com/actonDev/SDL/compare/release-2.0.12...actonDev:feature/X11-CreateWindowFrom-OPENGL fro the actual code changes
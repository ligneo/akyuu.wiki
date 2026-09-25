## Reporting a problem

Open an [issue](https://github.com/ligneo/akyuu/issues). Please include:

- your distribution and desktop (e.g. Arch Linux, Hyprland)
- the media player or browser you were using
- the file name of the episode, if the problem is about detection
- the relevant part of the [debug log](Debug-Mode)

## Code

- The code follows the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
  for the most part. Run `clang-format` with the `.clang-format` file in the repository on
  everything you change.
- Keep things simple. Look for existing code before writing new code.
- Each commit should build on its own.
- Every source file starts with a license header. Add your own copyright line to a file when you
  make a real change to it, and never remove an existing one:

  ```cpp
  /**
   * Akyuu
   * Copyright (C) 2010-2026, Eren Okka
   * Copyright (C) 2026, Your Name <you@example.com>
   *
   * This program is free software: ...
   */
  ```

## Commit messages

One line, in the imperative mood, as in the existing history:

```
Fix the tray icon staying red after a recognized episode
```

No prefixes such as `feat:` or `fix:`.

## License

By contributing, you agree that your work is released under the
[GNU General Public License v3](https://github.com/ligneo/akyuu/blob/gui-classic/LICENSE) or later.

Akyuu can pick up where a Linux build of Taiga's Qt rewrite left off.

## What happens on the first run

Akyuu keeps its data in `~/.local/share/akyuu/data`. When that folder does not exist yet and
`~/.local/share/erengy/taiga/data` does, the first run copies Taiga's folder over:

- your anime list and history (`media.sqlite`)
- settings (`settings.json`) and accounts (`accounts.json`)
- torrent feed data, cache and logs

Taiga's folder is **left untouched**, so Taiga keeps working. The copy happens only once. After
that, the two programs no longer share anything.

## Things to do by hand

- **Quit Taiga first.** If both programs are open, both detect episodes and both update your list.
- **Autostart:** if Taiga started with your session, replace `taiga --minimized` with
  `akyuu --minimized` in your compositor's startup list. If you used the "start with the session"
  setting, Akyuu writes its own entry to `~/.config/autostart/Akyuu.desktop`. You can delete the
  old `Taiga.desktop` there.
- **Window rules:** the window class changed from `moe.taiga.Taiga` to `io.github.ligneo.Akyuu`.

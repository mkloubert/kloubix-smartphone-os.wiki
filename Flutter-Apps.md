# Flutter Apps

Back to [Home](Home).

You need phase 3 on the phone (see [Phases](Phases)).

| Command | Result |
|---|---|
| `./fp5 flutter-deploy <project-dir>` | Builds for arm64 in Docker, copies to the phone, starts it |
| `./fp5 flutter-deploy <project-dir> --no-run` | Same, but does not start it |

- The app shows in Phosh. There is no autostart.
- `fp5-deps.txt` in your project lists Debian packages the app needs: one per line, `#` for comments, no `pkg:arm64` names.
- The pub cache is the Docker volume `fp5-pub-cache`. Free space: `docker volume rm fp5-pub-cache`.
- `FP5_FLUTTER_CHANNEL` sets the channel. See [Configuration](Configuration).
- After a forced base rebuild, run `docker rmi fp5-flutter:latest`.

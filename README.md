# SleepNoMore

AI engineer, formerly back-end. These are my side projects, mostly a Hyprland desktop shell I use every day and tooling for Claude Code.

**Start with [sleepyshell](https://github.com/nninkovic95/sleepyshell):** a hobby project I use every day. A modular desktop shell for Hyprland on Arch Linux and its derivatives, with three floating islands, a control centre, notifications, a lock screen and a full settings app, all themed from your wallpaper. [Check the dependencies](https://github.com/nninkovic95/sleepyshell#dependencies).

[![sleepyshell, slide by slide: the desktop, the control centre, the notification list, the settings app, a new theme and the lock screen](https://github.com/nninkovic95/sleepyshell/raw/main/assets/clips/hero.webp)](https://github.com/nninkovic95/sleepyshell)

## Projects

- [sleepyshell](https://github.com/nninkovic95/sleepyshell): the desktop shell above, in Quickshell and Python with no build step. Every widget is a folder and every settings tab is a file. A [test kit](https://github.com/nninkovic95/sleepyshell/blob/main/tests/README.md) previews a change, and [`deploy.sh`](https://github.com/nninkovic95/sleepyshell/blob/main/tests/deploy.sh) backs up the live shell files and rolls back if the copied files fail verification or the shell fails to load.
- [clawd-band](https://github.com/nninkovic95/clawd-band): a Claude Code mod that puts an animated pixel-art Clawd, the weekly and five-hour usage bars, and their reset countdowns above the prompt. The usage bars need a Claude Pro or Max login. See the [requirements](https://github.com/nninkovic95/clawd-band#requirements).
- [greetd-qsgreeter](https://github.com/nninkovic95/greetd-qsgreeter): a separate login greeter for greetd on Hyprland, adapted from [upstream Qsgreeter](https://codeberg.org/migun/greetd-qsgreeter) via [taleroangel's GitHub mirror](https://github.com/taleroangel/greetd-qsgreeter). It supports keyboard navigation, shows PAM errors, and has [CI](https://github.com/nninkovic95/greetd-qsgreeter/actions) and an [AUR package](https://aur.archlinux.org/packages/qsgreeter-hyprland).
- [LLM Wiki](https://gist.github.com/5c92a6f112e50b39d3664722050df089): how I keep a technical knowledge base for my machine with Claude Code, built on Karpathy's pattern.

[![clawd-band during a session: Clawd changes pose with each step while the usage bars and their countdowns run](https://github.com/nninkovic95/clawd-band/raw/main/docs/demo/tour.gif)](https://github.com/nninkovic95/clawd-band)

## Follow along

Releases: [sleepyshell](https://github.com/nninkovic95/sleepyshell/releases) and [clawd-band](https://github.com/nninkovic95/clawd-band/releases). The three repositories above are MIT licensed.

## Contact

[LinkedIn](https://www.linkedin.com/in/nemanjaninkovic/) is the best way to reach me about work.

<!-- Owner: nninkovic95. Last reviewed 2026-12-06. Review this page before a job application, when a project is published or retired, on a role change, and on a major release of sleepyshell or clawd-band. Keep it to three images or fewer, and do not add dated statistics or screenshots: they go stale on the day they are taken. -->

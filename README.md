# gentoo f(s)ucks
Scripts that I use to maintain my system, and other stuff that's just kinda here

## Dependencies (?)
Basically everything depends on [sys-apps/coreutils](https://packages.gentoo.org/packages/sys-apps/coreutils) and [app-shells/bash](https://packages.gentoo.org/packages/app-shells/bash)
The update and reinstall scripts use functions from [app-portage/eix](https://packages.gentoo.org/packages/app-portage/eix) and [app-portage/gentoolkit](https://packages.gentoo.org/packages/app-portage/gentoolkit) and also update flatpak.
`fishlogin` obviously depends on [app-shells/fish](https://packages.gentoo.org/packages/app-shells/fish)
`kernel-update` depends on [app-alternatives/awk](https://packages.gentoo.org/packages/app-alternatives/awk)

## TODO:
- Maybe add a way to resume a failed update/reinstall from the place where it failed

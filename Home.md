**Welcome to the flh wiki!**

[https://deepwiki.com/FiveTechSoft/FiveLinux3](https://deepwiki.com/FiveTechSoft/FiveLinux3)

sudo zypper refresh

sudo zypper update

sudo zypper install fontconfig fonts-config liberation-fonts

sudo zypper install gnome-calculator // para asegurarnos de que el entorno gráfico queda instalado en WSL

sudo zypper install gedit // para ver los errores de FiveLinux

sudo zypper install pango pango-tools fontconfig

sudo zypper install dejavu-fonts liberation-fonts

sudo zypper install gcc git mc make

sudo zypper remove gtk2

sudo zypper install gtk3-devel pkg-config

pkg-config --modversion gtk+-3.0

sudo zypper install ncurses-devel

sudo zypper install pcre-devel

sudo zypper install libglade2-devel

sudo zypper install gtk3-devel pkg-config

wayland screen manager does **NOT** allow to move windows to a certain location. Use this workaround:

**GDK_BACKEND=x11** ./appname

or

export GDK_BACKEND=x11

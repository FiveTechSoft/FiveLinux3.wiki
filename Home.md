**Welcome to the flh wiki!**

wayland screen manager does **NOT** allow to move windows to a certain location. Use this workaround:

**GDK_BACKEND=x11** ./appname

or

export GDK_BACKEND=x11

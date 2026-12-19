# Breeze Soda · High Visibility Cursors

Available flavors: *Azure*, *Berry*, *Grape*, *Lemon*, *Menta* and *Orange*. 
Included sizes: 12, 18, 24, 30, 36, 42, 48, 54, 60, 66 and 72. 
Variations on the  [Breeze Light](https://github.com/KDE/breeze/tree/master/cursors) cursor theme.

## preview images:
![Azure cursors](breeze-res/images/breeze-0cf.png) 
![Berry cursors](breeze-res/images/breeze-f0c.png) 
![Grape cursors](breeze-res/images/breeze-c0f.png) 
![Lemon cursors](breeze-res/images/breeze-cf0.png) 
![Menta cursors](breeze-res/images/breeze-0fc.png) 
![Orange cursors](breeze-res/images/breeze-fc0.png)

## generate cursor files:
```sh
rm -rv breeze-???/cursors ; scales=0.5,0.75,1,1.25,1.5,1.75,2,2.25,2.5,2.75,3
kcursorgen --svg-theme-to-xcursor --svg-dir=breeze-0cf/cursors_scalable --xcursor-dir=breeze-0cf/cursors --sizes=24 --scales=${scales}
kcursorgen --svg-theme-to-xcursor --svg-dir=breeze-0fc/cursors_scalable --xcursor-dir=breeze-0fc/cursors --sizes=24 --scales=${scales}
kcursorgen --svg-theme-to-xcursor --svg-dir=breeze-c0f/cursors_scalable --xcursor-dir=breeze-c0f/cursors --sizes=24 --scales=${scales}
kcursorgen --svg-theme-to-xcursor --svg-dir=breeze-cf0/cursors_scalable --xcursor-dir=breeze-cf0/cursors --sizes=24 --scales=${scales}
kcursorgen --svg-theme-to-xcursor --svg-dir=breeze-f0c/cursors_scalable --xcursor-dir=breeze-f0c/cursors --sizes=24 --scales=${scales}
kcursorgen --svg-theme-to-xcursor --svg-dir=breeze-fc0/cursors_scalable --xcursor-dir=breeze-fc0/cursors --sizes=24 --scales=${scales}
``` 
 

## package tar archives:
```sh
tar --auto-compress --create --exclude=cursors_scalable --file=breeze-res/breeze-azure.tar.xz breeze-0cf
tar --auto-compress --create --exclude=cursors_scalable --file=breeze-res/breeze-menta.tar.xz breeze-0fc
tar --auto-compress --create --exclude=cursors_scalable --file=breeze-res/breeze-grape.tar.xz breeze-c0f
tar --auto-compress --create --exclude=cursors_scalable --file=breeze-res/breeze-lemon.tar.xz breeze-cf0
tar --auto-compress --create --exclude=cursors_scalable --file=breeze-res/breeze-berry.tar.xz breeze-f0c
tar --auto-compress --create --exclude=cursors_scalable --file=breeze-res/breeze-orange.tar.xz breeze-fc0
```
 

## links and documentation:
* [Breeze Neon - KDE Store](https://store.kde.org/p/2370995)
* [Breeze Soda - KDE Store](https://store.kde.org/p/2370995)
* [KDE / Breeze Cursors · GitHub](https://github.com/KDE/breeze/tree/master/cursors)
* [Create your own mouse cursor theme](https://develop.kde.org/docs/features/additional-features/cursor/)
* [kcursorgen and SVG cursors](https://blogs.kde.org/2025/01/12/kcursorgen-and-svg-cursors/)

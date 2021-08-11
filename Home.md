Welcome to the gjitenkai wiki!

# Build from source

## Linux 

### install required packages (Debian/Ubuntu) 

```sh
 sudo apt-get install libgtk-3-dev cmake libsoup-gnome2.4-dev
``` 

### Create make file 

``` 
 cmake . 
``` 

### Create binary 

```
 make  
```

### Install 

Copy binary and ressource files in the system

``` 
sudo make install
```

### Run 

``` 
gjitenkai
```

# Create an AppImage

* Build gjitenkai from source

* Download `linuxdeploy-x86_64.AppImage` from https://github.com/linuxdeploy/linuxdeploy/releases/tag/continuous

* Download `appimagetool-x86_64.AppImage` from appimage from and https://github.com/AppImage/AppImageKit/releases

* Make them exectuable with `chmod +x` 

* Put them inside a directory listed in your `$PATH`

* Run `bash utils/build_appimage.sh`

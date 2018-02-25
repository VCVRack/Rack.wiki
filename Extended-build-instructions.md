This page is there to enable users to document os/platform specific details concerning building the Rack project. Feel free to extend this page if you learned something that is not on it yet.

This information is supposed to be an extension to [README.md](https://github.com/VCVRack/Rack/blob/v0.5/README.md) so make sure you read that first.

## Interesting build options
TODO

## Platform specific instructions

### Linux

#### Ubuntu (17.10)
To build Rack on a clean Ubuntu install, You need to install a few libraries. You can do this like so:
```
sudo apt-get install libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libgl1-mesa-dev libglu1-mesa-dev zlib1g-dev libasound2-dev libgtk2.0-dev curl
```
### Windows
If you get this error when using this step:
`git submodule update --init --recursive`
> ': not a valid identifierline 89: export: `dashless



The reason is that there is a bug in minGW's implementation of envsubst.exe that comes bundled with the installation.

**Workaround** (within the MSYS2 MinGW 64-bit shell):

_Note: Only perform these commands if you get the error message!_

`mv /mingw64/bin/envsubst.exe /mingw64/bin/envsubst.exe.old`

then install:

`pacman -S gettext`

_More information can be here: https://github.com/Alexpux/MSYS2-packages/issues/735_


### OsX
TODO

#### Batch updating & rebuilding your existing (git)plugins from github - using Terminal
(learned this from [Phdsg](https://www.facebook.com/phdsg) )

I just takes two commands in two different directories

Within github>Rack>Plugins directory : `for d in *;do cd "$d";git pull;cd ..;done`

Within github>Rack directory : `make allplugins -j$(nproc)`

(the last -j$(nproc) command is an option to parallelise things over cores so if you have eg 4 cores, you would use "-j4")

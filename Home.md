Last update : Sep 17 2021

## Ubuntu

```
sudo apt update -y && \
sudo apt install -y gnome-tweak-tool chrony
```


#### Language & Keyboard input

* Click 'Mange Installed Languages' - 'Install/Remove Languages' - find Korean and click apply.
* Settings - Region & Language - add Korean(Hangul) input source.
* Choose Korean as an input source on the top right panel.

#### Gnome tweaks

* Keyboard & Mouse
  * Keyboard - Additional Layout Options - Caps Lock behavior - Caps Lock is also a Ctrl
* Startup Applications
  * Chrome
  * Dropbox
  * Slack
* Top Bar
  * Battery Percentage : `On`

#### Fonts
```
sudo apt install -y fonts-firacode fonts-inconsolata \
                    fonts-oxygen fonts-noto fonts-nanum \
                    fonts-roboto
```

https://fonts.google.com/
* Droid Sans Mono
* Consolas
* Montserrat

#### Map `rm` to trash


## Softwares


* Google chrome
```
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

* htop
```
sudo apt install htop
```

* [Dropbox](https://www.dropbox.com/install-linux)
* [Slack](https://slack.com/downloads/linux) : get `.deb`



## SpECTRE


### Using docker or singularity
* VSCode with Docker container https://spectre-code.org/dev_guide_quick_start_docker_vscode.html
* https://spectre-code.org/installation.html

### Native build (with clang)
```
cmake -D CMAKE_CXX_COMPILER=clang++ \
      -D CMAKE_C_COMPILER=clang \
      -D CMAKE_Fortran_COMPILER=gfortran \
      -D BOOST_ROOT=~/libs/boost_1_66_0 \
      -D CHARM_ROOT=/home/yoonsoo/libs/charm/multicore-linux-x86_64-clang \
      -D CATCH_INCLUDE_DIR=~/libs/Catch2/include \
      /home/yoonsoo/work/spectre
```

#### Blas
```
sudo apt-get install -y libopenblas-dev
```

#### Blaze 3.8
* https://bitbucket.org/blaze-lib/blaze/src/master/

#### Boost
* https://www.boost.org/users/download/

> Note : Required version is >= 1.60.0, but the latest version might not work

Error fix : add something like `-D BOOST_ROOT=~/libs/boost_1_66_0` to the spectre cmake command.

#### Brigand
* https://github.com/edouarda/brigand

#### Catch2
* https://github.com/catchorg/Catch2

#### Charm++

```
./build charm++ multicore-linux-x86_64 clang --with-production -j8 
```

`Could not find charm module EveryLB.  Make sure you have built the LIBS
  target when building charm++`
:
```
./build LIBS multicore-linux-x86_64-clang -j8
```

#### doxygen (optional)
dependency : flex, bison
```
sudo apt-get install flex-old
```


#### GSL library
* https://www.gnu.org/software/gsl/
```
sudo ./configure && sudo make && sudo make install
```

#### hdf5
* https://portal.hdfgroup.org/display/support/Building+HDF5+with+CMake

#### jemalloc
* https://github.com/jemalloc/jemalloc
```
sudo ./autogen.sh && sudo make && sudo make install
```

#### libsharp

#### libxsmm

#### yaml-cpp

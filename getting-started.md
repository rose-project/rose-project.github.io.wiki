# Getting started

## Prepare

Install yocto dependencies:

Ubuntu:
    $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat xterm

Download repo script:

    $ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > repo
    $ sudo mv repo /usr/local/bin/repo
    $ sudo chmod +x /usr/local/bin/repo

## Checkout

    $ mkdir rose-project
    $ cd rose-project

Stable version:

    $ repo init -u git@github.com:rose-project/rose-manifest.git -b master
    $ repo sync

Development version:

    $ repo init -u git@github.com:rose-project/rose-manifest.git -b dev
    $ repo sync

## Create build directory
 
### Basic rose
   
    $ cd scripts
    $ ./createBuild <BUILD_DIR>

### Villa images

    $ cd scripts
    $ ./createBuild -p villa <BUILD_DIR>

## Build an image

Use a new terminal session to source bitbake environment

    $ cd <BUILD_DIR>
    $ source ./init-env

Start building an image
    $ bitbake rose-image-minimal

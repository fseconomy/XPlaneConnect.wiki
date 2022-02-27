Important notes regarding XPlaneConnect

## Building on Ubuntu Linux

Building the plugin on Ubuntu Linux requires the following packages to be installed:

```bash
sudo apt install build-essential
sudo apt install cmake
sudo apt install gcc-multilib g++-multilib
```
## Building on Manjaro Linux

Manjaro ships with most packages already installed and ready for a multilib build. However, `make` is not available by default:

```bash
sudo pamac install gcc
sudo pamac install make
```

## Building the Plugin

```bash
mkdir build
cd build/
cmake ../xpcPlugin/
make
tar -czvf xplaneconnect-lin-{distro}-{version}.tar.gz XPlaneConnect
```


## Build Instructions
```
mkdir seL4Tron
cd seL4Tron
repo init -u ssh://git@github.com/jm--/seL4Tron.git -b manifest
repo sync
make tron_defconfig
make
make run
```

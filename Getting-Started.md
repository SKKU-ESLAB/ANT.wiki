# How to Get the Source Code

```
$ git clone https://github.com/SKKU-ESLAB/ANT
$ cd ANT
```

# How to Build the Sensor Driver code.
You can build the sensor driver code for the specific target board.
The target-dependent code is in the target/ directory.
```
 $ cd ${ANT_ROOT_DIR}
 $ cd target/<TARGET_BOARD>/sensor-drivers/
 $ cmake .
 $ make
 $ cd out/sensor-drivers/
```
The driver code and specification is in the out/sensor-drivers/ directory.
You need to copy it to the ANT sensor driver code directory
```
$ cp libsensors.so ${ANT_ROOT_DIR}/out/sensor-drivers/
$ cp sensor_config.json ${ANT_ROOT_DIR}/out/sensor-drivers/

```

# How to Install Prerequisites
It is dependent on target device.

In example of Raspberry Pi 2 or 3:

```
$ cd ${ANT_ROOT_DIR}
$ ./target/raspberry-pi2_3/install-deps-raspberry-pi2_3.sh
```

# How to Build
```
$ cd ${ANT_ROOT_DIR}
$ mkdir build
$ cd build
$ cmake ..
$ make -j4
```

# How to Install
In example of Raspberry Pi 2 or 3:

```
$ cd ${ANT_ROOT_DIR}
$ sudo ./scripts/install.sh --target=raspberry-pi2_3
```
# How to Run

```
$ sudo run_ant
```
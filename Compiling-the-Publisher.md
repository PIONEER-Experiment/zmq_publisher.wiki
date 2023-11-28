# Installing Dependencies
To compile the publisher, one first needs to pre-requisites:
1. ZeroMQ
2. cppZMQ

The later of which allows C++ usage of ZeroMQ. On modern operating systems, these can be installed as precompiled binaries.

## From Package Manager
Example Debian Based:
```
sudo apt update
sudo apt install libzmq3-dev
```

## From Source
### ZeroMQ
If necessary, one can also install from source:
```
git clone https://github.com/zeromq/libzmq.git
cd libzmq
./autogen.sh
./configure --prefix="/path/to/installation/directory_zmq"
make clean
make -j$(nproc)
make install -j$(nproc)
```
### cppzmq
```
git clone https://github.com/zeromq/cppzmq.git
cd cppzmq
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX="/path/to/installation/directory_cppzmq" -DCMAKE_PREFIX_PATH="/path/to/installation/directory_zmq"
make clean
make -j$(nproc)
make install -j$(nproc)
```

# Building and running the publisher
In the publisher root directory:
## Building the publisher
```
mkdir build
cd build
cmake ..
make install -j(nproc)
```
## Running the publisher
In the publisher root directory
```
./publisher
```
## Screening the publisher
In the publisher root directory
```
./screen_publisher [--no-log]
```
The --no-log flag will make the output not logged to a file

To stop the screen:
```
./stop_publiher_screen.sh
```

## Environment variables
If the publisher fails to compile, you can manually set the environment variables:
```
export ZEROMQ_ROOT=/path/to/zeroMQ/root
export CPPZMQ_ROOT=/path/to/cppzmq/root
```
and try building again. You can also manually add the paths and libraries to CMakeLists.txt




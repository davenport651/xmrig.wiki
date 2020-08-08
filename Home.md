Welcome to the xmrig wiki!

Build Instructions for davenport651

sudo yum install -y git make cmake gcc gcc-c++ libstdc++-static libuv-static hwloc-devel openssl-devel

git clone https://github.com/davenport651/xmrig.git

cd xmrig && mkdir build && cd build

cmake .. -DUV_LIBRARY=/usr/lib64/libuv.a -DWITH_HTTP=OFF

make

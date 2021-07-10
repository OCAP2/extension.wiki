OCAP requires GCC 9+ (to support c++17)
```bash
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install -y gcc-9 g++-9 libstdc++6
```
also zlib and curl
```
sudo apt install zlib1g
sudo apt install libcurl4-openssl
```
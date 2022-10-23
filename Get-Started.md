# Get Started

## Native

### Setup

On `ecl-comp-data` server, most libraries needed to run Agora are already installed in `/opt` (do not modify). At first-time setup, you'll need to run a few setup scripts to load these libraries.

```shell
$ ./config_ci.sh  # setup ci
$ ./scripts/ubuntu.sh  # install linux packages
$ source /opt/intel/oneapi/setvars.sh  # Source Intel OneAPI Toolkits
```

### Build Agora

As described in `README.md`, build Agora by running

```shell
$ cd Agora
$ mkdir build
$ cd build
$ cmake ..
$ make -j
```

Test if everything is setup correctly. You must pass all tests.

```shell
$ ./test/test_agora/test_agora.sh 10 out
```

## Docker

Run Agora on Docker. Use `Dockerfile` to build the Docker image and run a container.

```shell
$ cd Agora/docker
$ docker build -t [tag name] .   # [tag name] e.g. agora
$ docker run -it --name [container name]  --shm-size 16G --publish \6666:\6666  --volume /path/to/Agora:/Agora agora:latest
```

It's easier to work inside the Docker container using `tmux` so that you don't accidently exit from the container. You can detach the Docker container using `ctrl+p, ctrl+q`. Some useful Docker commands are

- `docker ps`: lists all running containers
- `docker images`: lists all built images
- `docker rmi [id]`: remove image
- `docker rm [id]`: remove container

```shell
$ apt-get -y install -y ncurses-term
$ wget https://registrationcenter-download.intel.com/akdlm/irc_nas/18236/l_BaseKit_p_2021.4.0.3422.sh
$ sudo bash l_BaseKit_p_2021.4.0.3422.sh
```

Install the Intel oneAPI toolkits including the Math Kernel Library (MKL) by running the GUI. After the installation is complete, set the environment variables by running

```shell
$ source /opt/intel/oneapi/setvars.sh --force
```

No need to re-run this at later logins, since this line is included in the `~/.bashrc` through `Dockerfile`.

## Build Error

### GCC Error

If you encounter an error such as
```bash
./build/agora: /usr/lib/x86_64-linux-gnu/libstdc++.so.6: version `GLIBCXX_3.4.26' not found (required by ./build/agora)
```
installing the `gcc-9` and `libstdc++6` might help.
```bash
$ apt-get -y install -y software-properties-common
$ add-apt-repository ppa:ubuntu-toolchain-r/test
$ apt -y update && apt-get -y install -y -y gcc-9 libstdc++6
```

### ICC Error

```bash
In file included from /Agora/src/common/modulation.cc:1:
/Agora/src/common/modulation.h:10:10: fatal error: common_typedef_sdk.h: No such file or directory
   10 | #include "common_typedef_sdk.h"
```

error occurs when the Intel C++ compiler `icc` is not installed. `icc` can be installed as part of Intel oneAPI HPC Toolkit from [here](https://www.intel.com/content/www/us/en/develop/documentation/installation-guide-for-intel-oneapi-toolkits-linux/top/installation/install-using-package-managers/apt.html).


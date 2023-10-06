# wifi-module

[TOC]

## Introduction

This is the Eyes'ON wifi probe which monitor infomations about wifi.

## Building, installing, running and testing

### Docker container

You could install all tools needed for testing and developing on your local machine, but it is easier to just use a pre-configured environment. Such an environment is already prepared for you as a docker container.

### Install Docker Engine

Before a container can be used, a container engine is needed. The most common available container engine is `Docker`.

How to install the `Docker Engine` depends on the Linux distribution you are using. 

- [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu)
- [Get Docker Engine - Community for Debian](https://docs.docker.com/install/linux/docker-ce/debian/)
- [Get Docker Engine - Community for Fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)
- [Get Docker Engine - Community for CentOS](https://docs.docker.com/install/linux/docker-ce/centos/)

If your distribution is not mentioned in the list above, you can look at this alternative:

- [Install from binaries](https://docs.docker.com/engine/install/binaries/)

Or search on the internet on how to install the docker engine for your distribution.

Please read [Post-installation steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/) after you installed the docker engine.


### Fetch Container Image

Once the docker engine is installed you can fetch the `eyeson-prpl` container image. The image can be fetched using the docker command: [docker pull](https://docs.docker.com/engine/reference/commandline/pull/).

Fetch the image:

```shell
docker pull nexusinternal.rd.softathome.com:5000/figaro/eyeson-prpl:master
```

Once you pulled the image, you are ready to set-up your workspace and create your container.

### Building

#### Building wifi-module

For this tutorial we assume that the workspace directory is called `~/workspace/`

1. Clone the git repository

    To be able to build it, you need the source code. So open the desired target directory and clone the application.

    ```bash
    cd ~/workspace
    git clone git@gitlab.com:soft.at.home/sah_figaro/eyeson/wifi-module.git
    ``` 

2. Launch Container

    To simplify docker run command, we use the script run_docker.sh.
    You can get it here: https://gitlab.com/soft.at.home/sah0352/my_tools/-/blob/main/run_docker.sh

    Start the docker:
    ```bash
    cd /home/$USER/workspace/wifi-module
    ./run_docker.sh nexusinternal.rd.softathome.com:5000/figaro/eyeson-prpl:master
    ```

    The name of the created container is a random sha1 hash. You can get it using `docker ps` command.

    To test that the container is working correctly execute the following command:

    ```bash
    docker exec -ti <sha1> /bin/bash
    ```

    This should open a terminal in your running container. The shared workspace directory should be available.

    From now, all commands provided should be executed in the container and not on your host system, unless otherwise specified.

3. Build it

    ```bash
    cd /home/$USER/workspace/wifi-module
    make
    ```

### Installing

#### Using make target install

You can use the install target in the makefile to install the plugin

```bash
cd /home/$USER/workspace/wifi-module
make install
```

#### Using package

From within the container you can create packages.

```bash
cd /home/$USER/workspace/wifi-module
make package
```

The packages generated are:

```
/home/$USER/workspace/wifi-module/wifi-module-<VERSION>.tar.gz
/home/$USER/workspace/wifi-module/wifi-module-<VERSION>.deb
```

You can copy these packages and extract/install them.

For ubuntu or debian distributions use dpkg:

```bash
sudo dpkg -i /home/$USER/workspace/wifi-module/wifi-module-<VERSION>.deb
```

### Running

#### Running wifi-module

To run wifi-module you can use the init.d script:
```bash
/etc/init.d/wifi-module start
```

If you want to run it without the script, you can run the binary directly:
```bash
cd /usr/lib/eyeson/modules/wifi-module
./wifi-module
```

### Testing

#### Run tests

1. Install dependencies

    No extra dependencies are needed for testing the `wifi-module`.

2. Run tests

    You can run the tests by executing the following command.
    
    ```bash
    cd /home/$USER/workspace/wifi-module
    make test
    ```
    
    This last will run the unit-tests and generate the test coverage reports in one go.

#### Coverage reports

The coverage target will generate coverage reports using [gcov](https://gcc.gnu.org/onlinedocs/gcc/Gcov.html) and [gcovr](https://gcovr.com/en/stable/guide.html).

A summary for each file (*.cc file) is printed in your console after the tests are run.
A HTML version of the coverage reports is also generated. These reports are available in the output directory of the compiler used.
Example: using native gcc
The HTML coverage reports can be found at `/home/$USER/workspace/wifi-module/output/coverage/report`

You can easily access the reports in your browser.
On the host:
```bash
cd /home/$USER/workspace/wifi-module
firefox output/coverage/report/wifi-module_coverage.html
```

#### Tests reports

Test reports can be found in `/home/$USER/workspace/wifi-module/output/test/report`.
The most interesting part is in `Temporary` folder:
- `LastTest.log` file which contains traces of the test execution.
- `MemoryChecker.<i>.log` files contains the valgrind logs for each test in the order it was run (cf `LastTest.log`).


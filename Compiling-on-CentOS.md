## CentOS 8

#### Enable PowerTools to install lua-devel
    $ sudo sed -i 's/enabled=0/enabled=1/g' /etc/yum.repos.d/CentOS-PowerTools.repo

#### Install this package to get pugixml-devel
    $ sudo dnf install epel-release  # for pugixml-devel cryptopp-devel
    $ sudo dnf install git cmake gcc-c++ boost-devel gmp-devel mariadb-devel make lua-devel pugixml-devel cryptopp-devel

#### 2. Download the source code

    $ git clone https://github.com/otland/forgottenserver.git

#### 3. Generate the build files

    $ cd forgottenserver
    $ mkdir build && cd build
    $ cmake ..

#### 4. Build

    $ make


## CentOS 7

#### 1. Install the required software

The following command will install Git, CMake, a compiler and the libraries used by The Forgotten Server.

Git will be used to download the source code, and CMake will be used to generate the build files.

    $ sudo yum install epel-release  # for cmake3 pugixml-devel cryptopp-devel
    $ sudo yum install git cmake3 gcc-c++ boost-devel gmp-devel mariadb-devel lua-devel pugixml-devel cryptopp-devel

#### 2. Download the source code

    $ git clone https://github.com/otland/forgottenserver.git

#### 3. Generate the build files

    $ cd forgottenserver
    $ mkdir build && cd build
    $ cmake3 ..

#### 4. Build

    $ make

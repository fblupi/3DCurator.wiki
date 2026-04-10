### Install the required software

#### Install Xcode

Install Xcode from the App Store.

Once Xcode has been successfully installed, you have to install Xcode Command Line Tools. Open a terminal and run:

```
$ xcode-select --install
```
#### Install Homebrew

Install Homebrew by running on a terminal:

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

#### Install libraries

3DCurator makes use of some libraries. To install them you can use brew. So open a terminal and run:

```
$ brew install cmake boost opencv qt vtk itk
```

Last libraries version tested are:

- CMake 4.3.1
- Boost 1.90.0
- OpenCV 4.13.0
- Qt 6.11.0
- VTK 9.5.2
- ITK 5.4.5

### Download the source code

Clone the repository with the source code by running on terminal:

```
$ git clone https://github.com/fblupi/3DCurator.git
```

You can also fork the repository and use ssh to clone it:

```
$ git clone git@github.com:your-github-user/3DCurator.git
```

### Compile and run

Create a build folder and generate `makefile`:

```
$ mkdir build
$ cd build
$ cmake ..
```

Generate executable:

```
$ make
```

Run it from Finder by opening the generated 3DCurator.app file or running in a terminal:

```
$ 3DCurator.app/Contents/MacOS/3DCurator
```

### Generate executable

Install `dylibbundler`


```bash
brew install dylibbundler
```

Bundle the app (it takes some time) and generate the zip to distribute it:

```bash
sh bundle-mac.sh
cd build && zip -r 3DCurator.zip 3DCurator.app
```

---

If you have some error during this process, please read the [FAQ](https://github.com/fblupi/3DCurator/wiki/FAQ-Development) before contacting us.
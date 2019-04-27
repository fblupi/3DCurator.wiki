### 1. Install the required software

#### 1.1. Install Visual Studio

Download [Visual Studio Community 2019](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx) and install.

#### 1.2. Install CMake

Download [CMake 3.14.2](https://cmake.org/files/v3.14/cmake-3.14.2-win64-x64.msi) and install.

#### 1.3. Install Qt

Download [Qt5.12.3](http://download.qt.io/official_releases/qt/5.12/5.12.3/qt-opensource-windows-x86-5.12.3.exe) and install for `msvc2017 64-bit`.

After installing it, create a new environment variable `QTDIR` with the value `C:\Qt\Qt5.12.3` and add `C:\Qt\Qt5.12.3\5.12.3\msvc2017_64\bin` to the path.

#### 1.4. Install Boost

Download [Boost 1.70.0](http://sourceforge.net/projects/boost/files/boost/1.70.0/) and extract the compressed file. Open Development Command Prompt for VS2019 in the folder where we have extracted the files and type:

```
> bootstrap.bat
> b2 toolset=msvc --build-type=complete --abbreviate-paths address-model=64 install -j4
```

When finished, create a new environment variable `BOOST_ROOT` with the value `C:\Boost`

#### 1.5. Install OpenCV

Download [OpenCV 4.1.0](https://sourceforge.net/projects/opencvlibrary/files/4.1.0/opencv-4.1.0-vc14_vc15.exe/download) and extract to `C:\OpenCV\4.1.0\`. Create two new environment variables:

- `OPENCV_ROOT` with the value `C:\OpenCV\4.1.0\opencv\build\x64\vc15`
- `OPENCV_DIR` with the value `C:\OpenCV\4.1.0\opencv\build\x64\vc15\lib`

and add `C:\OpenCV\4.1.0\opencv\build\x64\vc15\bin` to the path. 

#### 1.6. Install VTK

Download [VTK 8.2.0](http://www.vtk.org/files/release/8.2/VTK-8.2.0.zip) and extract files in `C:\VTK\8.2.0\src`. Open CMake and complete the fields:

- src: `C:\VTK\8.2.0\src`
- build: `C:\VTK\8.2.0\build\msvc2019_64`

Use `Visual Studio 16 2019` as the generator and configure. When finished, check this option: `VTK_Group_Qt` and configure until there is no red option. Then press generate. It will create some files and folders in `C:\VTK\8.2.0\build\msvc2019_64`.

Open `VTK.sln` and build `ALL_BUILD` in *Release* mode (wait for a long time until it finishes). Once it has finished, create a new environment variable `VTK_DIR` with the value `C:\VTK\8.2.0\build\msvc2019_64` and add `C:\VTK\8.2.0\build\msvc2019_64\bin\Release` to the path.

#### 1.7. Install ITK

Download [ITK 4.13.2](https://sourceforge.net/projects/itk/files/itk/4.13/InsightToolkit-4.13.2.zip/download) and extract files in `C:\ITK\4.13.2\src`. Open CMake and complete the fields:

- src: `C:\ITK\4.13.2\src`
- build: `C:\ITK\4.13.2\build\msvc2019_64`

Use `Visual Studio 16 2019` as the generator and configure. When finished, check this option: `Module_ITKVtkGlue` and configure until there is no red option. Then press generate. It will create some files and folders in `C:\ITK\4.13.2\build\msvc2019_64`.

Open `ITK.sln` and build `ALL_BUILD` in *Release* mode (wait for a long time until it finishes). Once it has finished, create a new environment variable `ITK_DIR` with the value `C:\ ITK\4.13.2\build\msvc2019_64` and add `C:\ ITK\4.13.2\build\msvc2019_64\bin\Release` to the path.

### 2. Download the source code

Clone the repository with the source code by running on terminal:

```
> git clone https://github.com/fblupi/3DCurator.git
```

You can also fork the repository and use ssh to clone it:

```
> git clone git@github.com:your-github-user/3DCurator.git
```

### 3. Compile and run

Open CMake and complete the fields:

- src: `%PROJECT_PATH%\src`
- build: `%PROJECT_PATH%\build`

Use `Visual Studio 16 2019` as the generator and configure until there is no red option. Then press generate. It will create some files and folders in `%PROJECT_PATH%\build`.

Open `3DCurator.sln`. It will launch Visual Studio. Set 3DCurator solution as default project and build, open *Project Properties* go to *Configuration Properties > Linker > System* and:

- In *SubSystem* select the option *Windows (/SUBSYSTEM:WINDOWS)*
- In *Enable Large Adresses* select the option *Yes (/LARGEADRESSAWARE)*

Build the solution and, once compiled, copy to the `build\Release` folder the DLL files `libEGL.dll`, `libGLESv2.dll`, `Qt5Core.dll`, `Qt5Gui.dll` and `Qt5Widgets.dll` from `C:\Qt\Qt5.12.3\5.12.3\msvc2019_64\bin`.
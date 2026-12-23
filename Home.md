<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/mozahzah/IEResources/raw/master/IE-Brand-Kit/IE-Logo-Alt-NoBg.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/mozahzah/IEResources/raw/master/IE-Brand-Kit/IE-Logo-NoBg.png">
  <img alt="IELogo" width="128">
  </picture>
</div>

# Welcome to the Synchra Wiki!

**Synchra** is a high-performance concurrency library providing modern concurrent data structures and other primitives.

***

## Getting Started

Launch your preferred terminal and navigate to a empty working directory.  
Clone Synchra to the working directory. 
```bat   
git clone -b release https://github.com/mozahzah/Synchra.git
cd Synchra
git checkout release
```
Synchra uses CMake as its build system. To get started, ensure you have CMake installed and follow these steps:

1. **Generate Build Files:**  
    ```bat
    cmake -S . -B ./build -DCMAKE_BUILD_TYPE=Release
    ```
    This command creates a `./build` directory where all the CMake-generated files will be placed.

2. **Build Synchra:**  
    ```bat
    cmake --build ./build --config=Release
    ```
    After building, you can find the library in the `./build/bin` directory named `Synchra.dll`.

3. **Run the Demo:**  
    Locate and double-click `SynchraDemo.exe` in the `./build/bin/` or `./build/bin/<config>` directory or run 
    ```bat
    ./build/bin/SynchraDemo.exe
    :: ./build/bin/Debug/SynchraDemo.exe
    :: ./build/bin/Release/SynchraDemo.exe
    ``` 

## Integrating Synchra

To integrate the built Synchra library into your application:

1. **Include Synchra in Your Project:**  
    Add the Synchra directory to your application's project directory or if your application is using Git simply call:
    ```bat
    git submodule add -b release https://github.com/mozahzah/Synchra.git ThirdParty/Synchra
    git submodule init .
    ```

2. **Update `CMakeLists.txt`:**  
    In your application's `CMakeLists.txt`, include Synchra by adding:
    ```cmake
    add_subdirectory(<path_to_Synchra>)
    # Example: add_subdirectory(ThirdParty/Synchra)
    target_link_libraries(<your-target> PUBLIC Synchra)
    ```

3. **Build Synchra:**  
    Synchra is a header-only library that integrates directly into your project during the build process.

4. **Verify Integration:**  
    Add Synchra directory to your includes.  
    Include the `Synchra.h` file in your application and verify the integration.
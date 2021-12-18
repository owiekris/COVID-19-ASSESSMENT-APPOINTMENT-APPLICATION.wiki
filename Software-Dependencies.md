We rely on third-party software to run our tool. On this page, we enumerate these dependencies and provide information for obtaining them.

- Windows Users
- macOS Users
- Linux Users
## Windows Users
### 1. cygwin
Our software is meant to run on UNIX-like systems. If you want to run our software on Windows, we strongly recommend you to use the Cygwin DLL. Further instructions about how to install Cygwin can be found [here.](https://cygwin.com/install.html)
### 2. GNU C Compiler, Git, Make, and CMake
After installing Cygwin, open a Windows terminal (type cmd on your Windows search) and type the following commands:
```
cd c:\\cygwin64
setup-x86_64.exe -q -P chere -P wget -P gcc-g++ -P make -P diffutils -P libmpfr-devel -P libgmp-devel -P libmpc-devel -P git -P cmake
```
## macOS Users

## Linux Users
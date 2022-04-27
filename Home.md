# linux
[ubuntu 16.04 setting](ubuntu-16.04-settings)

[ubuntu 22.04 install putty](ubuntu-22.04-install-putty)

[centos7 settings](centos7-settings)

# python
[python C++ module by pybind11 in Ubuntu and Windows](https://www.jianshu.com/p/9619f8f02891)

[anaconda should install](anaconda-should-install)

# AutoCAD .NET C#
[vs2010 AutoCAD 2014 debug setting](vs2010-AutoCAD-2014-debug-setting)

# C#
[vs2010 with Json.NET](vs2010-with-Json.NET)

# C++
[c11 tutorial](https://thispointer.com/c11-tutorial/)

[opengl offscreen software rendering on a server](https://blog.sigsegowl.xyz/opengl-offscreen-software-rendering-on-a-server/)

# OpenCascade install compile
## OpenCascade install compile on windows 10
- reference page https://blog.csdn.net/qq_38689346/article/details/102946913
- download opencascade-7.6.0-vc14-64.exe in https://dev.opencascade.org/release
- open "Developer Command Prompt for VS 2017"
- drop "C:\OpenCASCADE-7.6.0-vc14-64\opencascade-7.6.0\msvc.bat" to prompt windows, and "return key"
- compile debug and release

## set my OpenCascade project

- vs2019 -> solution -> project -> mouse right cilck -> Properties ->  release -> Configuration Properties -> linker -> gerneral -> additioal lib dir ->
C:\OpenCASCADE-7.6.0-vc14-64\opencascade-7.6.0\win64\vc14\libd change to C:\OpenCASCADE-7.6.0-vc14-64\opencascade-7.6.0\win64\vc14\lib 
- vs2019 -> solution -> project -> mouse right cilck -> Properties ->  release -> Configuration Properties -> debug -> enviroment -> PATH=C:\OpenCASCADE-7.6.0-vc14-64\opencascade-7.6.0\win64\vc14\bin;C:\OpenCASCADE-7.6.0-vc14-64\openvr-1.14.15-64\bin\win64;C:\OpenCASCADE-7.6.0-vc14-64\freeimage-3.17.0-vc14-64\bin;C:\OpenCASCADE-7.6.0-vc14-64\ffmpeg-3.3.4-64\bin;QT_QPA_PLATFORM_PLUGIN_PATH=%QTDIR%\plugins\platforms\;$(Path)
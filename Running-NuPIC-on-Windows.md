# NuPIC on Windows

> **This initiative is a work in progress!**

First steps toward a Windows build for NuPIC have been taken in `nupic.core`. See https://github.com/numenta/nupic.core/tree/master/external/windows64 for some details. 

See also: http://www.youtube.com/watch?v=kwXHO8t8RrE

 ## Installing

Out of the box, `pip install nupic`  won't work on windows, since nupic is 64 bit only, you need to have 64 bit python installed along with a 64bit compiler toolchain. Specifically VS2008 since that's what python2 is built with.

You can get a copy of VS2008 from here: http://download.microsoft.com/download/E/8/E/E8EEB394-7F42-4963-A2D8-29559B738298/VS2008ExpressWithSP1ENUX1504728.iso . When you install, just install "Visual C++  2008 Express Edition".

The 64bit windows toolchain is included with VS2008 Professional Edition and above (so if you have the Express edition linked above, you won't have access). Luckily, you can get the tools through the Windows 2008 SDK available here: https://www.microsoft.com/en-au/download/details.aspx?id=11310 .

When you install it, you should have these options selected: 

![windows sdk instructions](http://puu.sh/lZZb2/e35e402f93.png)

Then, from command prompt, do:

```
"C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin\vcvarsx86_amd64.bat"
pip install nupic
```
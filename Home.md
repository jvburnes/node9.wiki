<img src="https://github.com/jvburnes/node9/blob/master/images/totoro-spirit.png" width="250">
##Welcome to the Node9 wiki!
Node9 is a hosted, hybrid distributed OS based on Bell Labs Inferno and scripted in Lua.  It uses the LuaJIT virtual machine in place of Inferno's Dis VM and Limbo language.

###Current Status

Currently Node9 compiles and runs on OSX and is being enabled for native compilation on Linux, BSD and Windows with eventual cross-compilation to the Android NDK.  We appreciate your patience in these early days.  There are lot of platform build and functional changes being applied.

Update: 06/25/2015

We've switched over to premake5 and restructured the premake files to target multiple platforms.  It still just compiles on OSX, but hopefully in a few days we'll at least have Linux compiling properly.  Once this first port works I'll outline the process in the hacking guide so other ports can be performed easily.
<img src="https://github.com/jvburnes/node9/blob/master/images/totoro-spirit.png" width="250">
##Welcome to the Node9 wiki!
Node9 is a hosted, hybrid distributed OS based on Bell Labs Inferno and scripted in Lua.  It uses the LuaJIT virtual machine in place of Inferno's Dis VM and Limbo language.

###Current Status

Currently Node9 compiles and runs on OSX and is being enabled for native compilation on Linux, BSD and Windows with eventual cross-compilation to the Android NDK.  We appreciate your patience in these early days.  There are lot of platform build and functional changes being applied.

Update: 06/25/2015

We've switched over to premake5 and restructured the premake files to target multiple platforms.  It still just compiles on OSX, but hopefully in a few days we'll at least have Linux compiling properly.  Once this first port works I'll outline the process in the hacking guide so other ports can be performed easily.

Update: 06/28/2015

I've just completed the port to linux/gcc.  There were a fair number of things that OSX/clang just didn't care about or ignore while GCC barfed on them.  While clang/llvm was a lot more anal-retentive by default with the source code, the gcc/ld link-loader conventions required a fair number of modifications to support a relatively exotic mix of static and dynamic linking.  I'll post these updates tonight or tomorrow morning which also include patches to dynamically set the root host runtime directory in a platform-dependent way. 

Hopefully these fixes will make the port to BSD and Windows easy also.  
<img src="https://github.com/jvburnes/node9/blob/master/images/totoro-spirit.png" width="250">
##Welcome to the Node9 wiki!
Node9 is a hosted, hybrid distributed OS based on Bell Labs Inferno and scripted in Lua.  It uses the LuaJIT virtual machine in place of Inferno's Dis VM and Limbo language.

###Current Status

Currently Node9 compiles and runs on OSX and Linux 64 x86_64 and is being enabled for native compilation on BSD and Windows with eventual cross-compilation to the Android NDK.  We appreciate your patience in these early days.  There are lot of platform build and functional changes being applied.

Update: 07/23/2015

Both Linux and OSX 64 bit platforms appear to work.  Some corrections were required in GCC
link stage on Linux to get it working out of the box.   

I did quite a bit of work this evening on getting the FreeBSD port operational.  Even though
premake5 isn't available yet for FreeBSD, you can premake on Linux or OSX and use the generated
makefiles.  Node9 on FreeBSD builds and starts, but there is some strangeness causing kernel
panics.  Once I attach a debugger it will probably become obvious.

Hang in there.  Once I get FreeBSD ported, Net and Open should be fairly straightforward.

Then comes Windows.  That will be at least a couple days work.

Update: 06/28/2015

I've just completed and uploaded the changes for the linux/gcc port.  There were a fair number of things that OSX/clang just didn't care about or ignored while GCC barfed on them.  While clang/llvm was a lot more anal-retentive by default with the source code, the gcc/ld link-loader conventions required a fair number of modifications to support a relatively exotic mix of static and dynamic linking. 

Please refer to the hackers guide for information about porting to new platforms.  Currently we need people to checkout and build on OSX and Linux 64 bit.   We also need people to try porting to the BSDs and Windows 64-bit.

 
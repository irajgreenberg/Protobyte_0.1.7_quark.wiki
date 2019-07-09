## Thanks for your interest in Protobyte ('**Pb**').

**Pb** is a C++ creative coding library, very much in the tradition of the great [Processing](https://processing.org/) and [openFrameworks](https://openframeworks.cc/) projects. Unlike these other projects, **Pb** was not developed to be publicly released, but instead emerged out of my own idiosyncratic creative mucking. Some people on Facebook wanted to learn more about **Pb**, and to even try it; so I thought it was high time to at least give a quick-start intro. I strongly recommend you read this entire document prior to attempting to work with **Pb** (you've been warned.)

### Platform and IDE
At present, **Pb** runs on Windows 10+, in the Microsoft Visual Studio development environment. In theory, **Pb** should be able to run on OSX and Linux and in any IDE that supports C++. 

### How it works:
The following files coordinate most of the setup of **Pb**, usually quietly in the background:

* _ProtoMain.cpp_
* _ProtoPlasma.cpp_
* _ProtoBaseApp_

**ProtoMain** is the ignition key for **Pb** and works autonomously. The only reason to touch ProtoMain is to set the size of your canvas (there is another more direct way as well.)

```
int main(int argc, char const** argv) {
  new ijg::ProtoPlasm (2500, 1268, "ProtoController", new ProtoController());
  return EXIT_SUCCESS;
}
```

**ProtoPlasm** manages **Pb** integration with [GLFW](https://www.glfw.org/) and [GLEW](http://glew.sourceforge.net/). GLFW is a cross-platform windowing library. GLEW loads required OpenGL extensions, not included in Windows. [OpenGL](https://www.opengl.org/) is a cross-platform, decently high performance graphics library. You shouldn't need to mess with ProtoPlasm, but if you do, **Pb** may stop working abruptly.

**ProtoBaseApp** handles most of the heavy lifting enabling **Pb** to be relatively easy to work in. Similarly to ProtoPlasm, ProtoBaseApp does not need to be touched and doing so can cause immediate pain. That said, the most direct way to expand **Pb** is through ProtoBaseApp.

Each new **Pb** project also includes the files:
* ProtoController.h
* ProtoController.cpp

These files are created from templates, with just enough included boilerplate code for your project to compile and run. Shortly, we'll review a simple example using these files.

In addition to the files discussed, you may also add new classes to you **Pb** projects as well. If they're really useful, please send them my way for consideration into the core library.


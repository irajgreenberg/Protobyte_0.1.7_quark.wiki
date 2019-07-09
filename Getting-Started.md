## Thanks for your interest in Protobyte ('**Pb**').

**Pb** is a C++ creative coding library, very much in the tradition of the great Processing and openFrameworks projects. Unlike these other projects, **Pb** was not developed to be publicly released, but instead emerged out of my own idiosyncratic creative mucking. Some people on Facebook wanted to learn more about **Pb**, and even try it; so I thought it was high time to at least give a quick-start intro.

### Platform and IDE
At present, **Pb** runs on Windows 10+, in the Microsoft Visual Studio development environment. In theory, **Pb** should be able to run on OSX and Linux and in any IDE that supports C++. 

### How it works:
The following files coordinate most of the setup of **Pb**, usually quietly in the background:

* _ProtoMain.cpp_
* _ProtoPlasma.cpp_
* _ProtoBaseApp_

ProtoMain is only needed to set the size of your sketch (there is another way as well.)

```
int main(int argc, char const** argv) {
  new ijg::ProtoPlasm (2500, 1268, "ProtoController", new ProtoController());
  return EXIT_SUCCESS;
}
```




Comsci uses boost::asio internally.
Currently, Comsci uses Boost version 1.61.0
To install Boost:

0. **Extract the installation package to C:\Program Files\boost\boost_1_61_0.** (If you choose a different directory, change the *C/C++ -> Additional Include Directories* and *Linker -> General -> Additional Library Directories* settings in Visual Studio accordingly.)
0. Follow the instructions to build Boost. (In short, use `cmd`, `cd` to `C:\Program Files\boost\boost_1_61_0`, run `bootstrap`, and then run `.\b2`)
0. If you used a custom directory above, follow the directions given by `b2` when the build completes.
0. You're done!
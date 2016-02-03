These conventions must be followed when making commits, **especially in the master branch!** If you don't, a scary syntax monster will come and eat you alive.


**[Sample header file](https://drive.google.com/open?id=0B7yNTwO_KgKXeThCTk5RV0JGQVE)**

**[Sample source file](https://drive.google.com/open?id=0B7yNTwO_KgKXYU5BaC13YXF3OGs)**

Comments marked with "Comment -" do not actually belong in the file, as you may figure.

***
# General
- Every single header/source file must include the license on the top of the file. Exactly as it's written in the LICENSE file
- Never use tabs! You can set Visual Studio to replace all tabs with spaces
- Use `.hpp` and `.cpp` extensions, not `.h` or `.c`. For template implementation files use the extension `.inl`.
- Initialize every member variable in the class' initializer list.

***
# Commenting
- [Doxygen](https://www.stack.nl/~dimitri/doxygen/manual/index.html) is used to generate documentation
- Add at least some brief documentation to every public class, method and variable before merging into master
- When documenting methods, write **not** what the methods are, but rather **what they do**

**[Documented class header sample](https://drive.google.com/open?id=0B7yNTwO_KgKXZE14SjlZYVYxYXM)**
Minefunk is an advanced programming language that can be used to program Minecraft functions.

## The `funk` file format
Minefunk input files typically use the file extension `.funk`. They consist of one or more namespaces, each of which may contain other namespaces, fields or functions.

### example.funk
```
// Top-level namespace
namespace example_mod {

  // A namespace inside a namespace
  namespace nested_namespace {
    // A field
    const int ONE_HUNDRED_PI = 314;
  }

  // A function
  void install() {
    std::print("Installing Example Mod");
  }
}
```

More detail about different language constructs can be found here:
* [Namespaces](Namespaces)
* [Fields](Fields)
* [Functions](Functions)
* [Statements](Statements)
A namespace contains parts of the program in an organized module. A namespace declaration consists of the word `namespace`, followed by the name of the namespace, followed by the contents of the namespace inside `{}` curly brackets. Namespaces can contain other namespaces, fields and functions.
```
namespace example {
  // Contents of namespace
}
```

### Accessing other namespaces
Code inside a namespace can easily access fields and functions from within the same namespace using just their name. However, if you want to access fields or functions from a different namespace, you will have to qualify the name with the namespace name and the `::` double colon namespace operator.
```
namespace namespaceA {
  void sayHello() {
    $say hello!
  }
}

namespace namespaceB {
  void accessOtherNamespace() {
    namespaceA::sayHello();
  }
}
```

### The `std` namespace
Code from the standard library is contained inside the `std` namespace. The standard library contains useful functions which are common for many different use cases. For example, `std::print` is a function which posts a message to the chat.

### Namespaces after compilation
Namespaces represent the file hierarchy for compiled `.mcfunction` files. Fields lose their namespace entirely, and functions with parameters are renamed, but functions without parameters can still easily be called with the `/function` command. The top-level namespace represents the resource namespace in Minecraft, and other namespaces are delimited by `/` forward slashes. For example, a function `baz` in the namespaces `foo` and `bar` (`foo::bar::baz()`) can be invoked as follows: `/function foo:bar/baz`.
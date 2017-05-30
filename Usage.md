Minefunk is meant to be used on the command line.

Run the command `java -jar minefunk.jar <source-files> [options ...]`, where:
* `minefunk.jar` is the name of the Minefunk JAR file
* `<source-files>` is a list of input source files (wildcards line `*.funk` are allowed)
* `[options ...]` is a list of additional compiler options. To see a full list of these options, run `java -jar minefunk.jar`.

Here are a few examples:
* `java -jar minefunk.jar my_mod.funk`
* `java -jar minefunk.jar commands.funk --output path/to/output/directory`
* `java -jar minefunk.jar src/**.funk --output bin`
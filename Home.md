# Welcome to the JLine 2.x wiki!

Jline is a java library for handling console input and editing, similar to [GNU Readline](www.gnu.org/s/readline/) or the BSD licensed [Editline](http://www.thrysoee.dk/editline/) libraries.  Like these libraries, JLine provides emacs and vi editing modes, however it is written entirely in pure Java and is thus portable to a wide variety of platforms without having to worry about carrying around platform specific code, which is required by almost all other java line editing tools.

JLine 2.x is an evolution of [JLine](https://github.com/jline/jline) which was previously maintained at [SourceForge](http://jline.sourceforge.net/).

## Features

JLine sports the following major features:

* **Command history** - Lines that have been previously entered may be recalled and edited and can be persisted so that they are available across sessions of your program.
* **Line editing** - JLine allows full editing of the current command line and attempts to mimic as much of the behavior of [GNU Readline](www.gnu.org/s/readline/) as possible, including support for both emacs and vi key mappings.
* **Completion** - JLine provides a pluggable mechanism for implementing command line tab completion (of course completion can be bound to any key you wish).
* **Custom Key bindings** - Keys may be arbitrarily remapped to perform a specific action, and JLine attempts to honor any mapping that is set in your existing readline **.inputrc** file.
* **Character Masking** - Input may be gathered from the user without any visual feedback. This is useful for prompting for passwords.
* **100% Java** - Most importantly, JLine is written entirely in Java and is completely self contained. Programs wishing to provide command line editing of console input only need the jline-*.jar to function.

## License

JLine is distributed under the [BSD](http://www.opensource.org/licenses/bsd-license.php) license, meaning that you are completely free to redistribute, modify, or sell it with almost no restrictions. For more information on the BSD license, see [http://www.opensource.org/licenses/bsd-license.php]. 

## Topics
* [Using JLine](http://github.com/jline/jline2/wiki/Using-JLine)
* Developing with JLine
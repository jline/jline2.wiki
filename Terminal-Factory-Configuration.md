JLine 2 uses a factory to create new terminals.  The behavior of this factory is configurable.

### Basic

Available terminal types:

* Unix (optional ANSI support)
* ANSI Windows (optional ANSI support)
* Unsupported

By default the type will be determined automatically, however this doesn't always pick the right implementation.  To configure the terminal type set the property:

    jline.terminal=_type_

Where _type_ is one of (ignoring case, except for implementation):

* auto
* unix
* win
* windows
* none
* off
* false
* _class implementing jline.Terminal_

The `none`, `off` and `false` values all configure an unsupported terminal type.

### Advanced 

In addition to the system property you can configure the factory programmatically calling:

    jline.TerminalFactory.configure(String type)

New terminal _types_, internally referred to as _flavors_ can also be managed with:

    jline.TerminalFactory.registerFlavor(Flavor flavor, Class<? extends Terminal> type)

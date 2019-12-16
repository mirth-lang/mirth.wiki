Since Mirth is a work-in-progress, there's currently no distribution or binaries to work with. Nevertheless, you can try Mirth out today if you're willing to put up with some manual setup and the vagaries of an unfinished product.

### Pre-requisites

The only pre-requisite for running Mirth, as it exists today, is to have Python3 installed on your system. Most operating systems come with Python3 pre-installed, but you can check out the [installation instructions on the Python website](https://www.python.org/downloads/). Mirth is known to work with the latest version of Python3, but it will most likely work with older versions as well. [Please let us know if it doesn't work for you.](https://github.com/mirth-lang/mirth/issues)

### Running The (Bootstrap) Interpreter

To try Mirth, check out the **mirth-lang/mirth** repository:

    git clone https://github.com/mirth-lang/mirth.git

Then `cd mirth`. You can run the Mirth REPL:

    python3 bootstrap/mirth.py

Note that this is the *bootstrap* REPL, which means it is not intended to be used at all, except for fun. This REPL currently has some problems recovering safely from a type error.

A better way to use the bootstrap interpreter is to interpret Mirth modules or packages.

You can interpret modules directly:

    python3 bootstrap/mirth.py FILEPATH

Or directory trees of modules (i.e. packages):

    python3 bootstrap/mirth.py DIRECTORY

You can try this out. Save the following code as `hello-world.mth`:

    main : --
    main = "Hello world!" _prim_unsafe_print

Then run it with `python3 bootstrap/mirth.py hello-world.mth`:

    Hello world!
    []

This means the bootstrap interpreter is working, at least.

### Installing Vim Syntax Highlighting

To install the Vim syntax highlighting, you will need Pathogen installed, and then run:

    make install-vim

Or copy the `tools/mirth-vim` folder into `~/.vim/bundles`. 
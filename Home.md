Welcome to the tchip16 wiki!

#### Installation

###### Linux:

*    untar the tchip16_X.x.x.tar.gz archive
*    in the resulting folder, run make clean all
*    run sudo make install
*    to uninstall, run sudo make uninstall 

##### Windows:

* Extract the tchip16_X.x.x.zip archive
* Consider adding the resulting directory to your PATH 

#### Usage

On linux, enter `man tchip16` or `tchip16 --help` or consult the README. On windows, enter `tchip16.exe --help` or consult the README.


Linux: ./tchip16 <source> [-o dest] [-m|--mmap] [-a|--align] [-z|--zero] [-r|--raw] [-h|--help] [--version]

Windows: tchip16.exe <source> [-o dest] [-m|--mmap] [-a|--align] [-z|--zero] [-r|--raw] [-h|--help] [--version]

(< >:required, [ ]:optional)

    compiles file(s) source
    output file is dest if -o is specified, output.c16 otherwise
    if -mmap is specified, outputs mmap.txt which lists the addresses of all the labels in the code. This is useful for hacking the ouput file, like -z
    if --align is specified, aligns labels and pads db's to 4-byte boundaries. This can be useful for optimized word-addressing, and hacking, but breaks text-displaying in current ROMs
    if --zero is specified, fill the output file with 0's after code until file size reache 64KB (65,536B). This is useful if you plan to hack the output file after compilation or modify its contents manually, and should be used with -m
    if --raw is specified, a headerless ROM is output.
    if --help is specified, the help text is displayed.
    if --version is specified, the version will be displayed. 

img_conv

Windows: img_conv.exe <source> <dest> [col_key]

    reads source and outputs corresponding dest
    if col_key is specified, all pixels of color col_key will be transparent 

Remember: source must be a 24-bit BMP file.

### FAQ

#### What is tchip16? What should I use it for?

tchip16 is an assembler for the Chip16 VM, which is detailed in the thread on Emuforums. You should use it to compile your code into a Chip16 binary file.

#### Is tchip16 available for my system?

tchip16 is cross-platform, in the sense that it does not include platform-specific code, and should build without problems on Linux, Mac OS X, and Windows. That said, no binaries are available for Max OS X for now -- you will have to compile from source if you use it. 
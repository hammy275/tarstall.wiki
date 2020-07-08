Assuming you already have tarstall installed, these following commands will actually let you use tarstall!

`tarstall -i` or `tarstall --install`: Installs an archive onto your system.
Ex. `tarstall -i ~/archive.tar.gz`

`tarstall -d` or `tarstall --dirinstall`: Installs a directory onto your system.
Ex. `tarstall -d ~/MyProgram/`

`tarstall -g` or `tarstall --gitinstall`: Installs a remote git repository onto your system. Ex. `tarstall -g https://github.com/hammy3502/scrcpy-gui.git`

`tarstall -s` or `tarstall --singleinstall`: Installs an executable program stored in a single file. Ex. `tarstall -s ~/my_program.AppImage`

`tarstall -r` or `tarstall --remove`: Removes an installed program from your system.
Ex. `tarstall -r archive`

`tarstall -l` or `tarstall --list`: Lists all installed programs.
Ex. `tarstall -l`

`tarstall -f` or `tarstall --first`: Runs first time setup.
Ex. `tarstall -f`

`tarstall -e` or `tarstall --erase`: Erases tarstall from your system along with any installed programs.
Ex. `tarstall -e`

`tarstall -v` or `tarstall --verbose`: Enables/disables verbose mode.
Ex. `tarstall -v`

`tarstall -u` or `tarstall --update`: Updates tarstall to the latest version.
Ex. `tarstall -u`

`tarstall -m` or `tarstall --manage`: Allows you to add a program to PATH, create binlinks, create and remove .desktop files, remove all binlinks and PATHs, or remove a program.
Ex. `tarstall -m my_program`

`tarstall -k` or `tarstall --remove-lock`: Removes lock that tarstall places when in use (should only be used if tarstall crashes).

`tarstall -c` or `tarstall --configure`: Allows you to configure tarstall.
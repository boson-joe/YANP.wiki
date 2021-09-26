-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----

+   **What it does**: <br>
    Creates a regular file and asks syntax plugin to insert a link to it into the text.<br>

+   **Defaults**: <br>
    The `file is created` in a directory of currently opened file.<br>
    The `file's name` is a text selected by the user. <br>
    The file is created with the following `contents`: file name, link to index file of the file's directory, link to date of creation. <br>
    A link to the newly created file is inserted into the text.<br>

+   **Customization**: <br>
    [Path of file's directory](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Directory-path-for-a-regular-file), 
    [file`s contents](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Default-contents-for-different-files), 
    [full or short home directory](https://github.com/boson-joe/YANP/wiki/YANP-Customization-path-absolute-or-not).<br>

+   **What to remap**: <br>
    `<Plug>YanpRegularFile`<br>

+   **Default remaps**: <br>
    `:nmap <leader>yr <Plug>YanpRegularFile`
    `:vmap <leader>yr <Plug>YanpRegularFile`

+    **Usage Example**: <br>
     ![regular_file](https://user-images.githubusercontent.com/85287376/134813755-efdca230-5aa0-4086-99ea-5e10e3253c88.gif "example of regular notes usage")

-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----
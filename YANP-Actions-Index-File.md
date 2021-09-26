-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----

+   **What it does**: <br>
    Creates an index file and a new sub-directory and asks syntax plugin to insert a link to it into the text.<br>

+   **Defaults**: <br>
    The `directory` with the selected text as a name `is created` in a directory of currently opened file.<br>
    The `index file` with a name `index.yanp` is created in a new directory.<br>
    The file is created with the following `contents`: topic (the created sub-directory name), link to index file of the upper sub-directory, link to main index file, date of file creation. <br>
    A link to the newly created file is inserted into the text.<br>

+   **Customization**: <br>
    [Path of sub-directory's directory](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Directory-path-for-an-index-file), 
    [file`s contents](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Default-contents-for-different-files), 
    [index file name](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Index-file-name), 
    [index file extension](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Index-file-extension), 
    [full or short home directory](https://github.com/boson-joe/YANP/wiki/YANP-Customization-path-absolute-or-not).<br>

+   **What to remap**: <br>
    `<Plug>YanpIndexFile`<br>

+   **Default remaps**: <br>
    `:nmap <leader>yd <Plug>YanpIndexFile`
    `:vmap <leader>yd <Plug>YanpIndexFile`

+    **Usage Example**: <br>
     ![index_file](https://user-images.githubusercontent.com/85287376/134813760-444fe53f-4131-4240-baae-4ba7c0990618.gif "example of an index file usage")

-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----
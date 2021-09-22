-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----

*   **What to customize**<br>
    When file you want a link for doesn't exist, it is created upon relevant action (except when files are not created, see [User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide)). This customization determines its' default contents.<br>     


*   **How to customize**<br>
    Define `g:YANPAddContentsToRegularFile` variable for regular files, `YANPAddContentsToIndexFile`  variable for index files, `YANPAddContentsToMainIndexFile` for the main index file, `YANPAddContentsToFastNote` for fast notes in your `vimrc`. It should be initialized with a `Funcref` to a function that determines and inserts the contents. It should accept one argument, that is a path for the file. <br>

*   **Customization example**<br>

>    let g:YANPAddContentsToRegularFile = function('MyFunction')<br>
>    <br>
>    function! MyFunction(file_path)<br>
>    &emsp; execute ('! echo "Lalala, default contents!" > ' .. a:file_path) <br>
>    function<br>

Refer to `:h function()` for reference.<br>

*   **How YANP can help**<br>

YANP provides a set of functions for most common contents:<br>
`YANPContentsFileName(file_path)` - files's name,<br>
`YANPContentsTopic(file_path)` - topic that unites several notes, which is a directory name of a file, if an index file is present,<br>
`YANPContentsFileIndex(file_path)` - link to index file of a current file, if present,<br>
`YANPContentsUpperIndex(file_path)`- link to an index file one directory up from a current file, if present,<br>
`YANPContentsMainIndex(file_path)` - link to the main index file, if present,<br>
`YANPContentsDate()` - current date.<br>

All of the functions return strings with the required content.<br>


*   **Default**<br>
    `Regular file` - file name, link to the file's index file, date;<br>
    `Index file` - topic, link to an upper index file, link to the main index file, date;<br>
    `Main Index file` - phrase 'This is YANP main index file.', date;<br>
    `Fast note file` - file name.<br>

-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----


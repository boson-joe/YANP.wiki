-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----

*   **What to customize**<br>
    How to open other files (but today's fast note) and what to do upon its opening.<br>     

*   **How to customize**<br>
    Define `g:YANPOpenSomeFile` variable in your `vimrc`. It should be initialized with a `Funcref` to a function, accepting a full path to a desired file as a string. YANP will determine a file and call your function with a path to this file as an argument.<br>

*   **Customization example**<br>

>    let g:YANPOpenSomeFile = function('MyFunction')<br>
>    <br>
>    function! MyFunction(file_path)<br>
>    &emsp; eval execute("edit " .. a:file_path)<br>
>    function<br>

Refer to `:h function()` for reference.

*   **Default**<br>
    `File is opened in a new window`<br>

-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----


-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----

*   **What to customize**<br>
    How to open today's fast note and what to do upon its opening.<br>     

*   **How to customize**<br>
    Define `g:YANP_EditFastNote` variable in your `vimrc`. It should be initialized with a `Funcref` to a function, accepting a full path to a desired file as a string. YANP will determine a fast note itself and call your function with a path to this fast note as an argument.<br>

*   **Customization example**<br>

>    let g:YANP_EditFastNote = function('MyFunction')<br>
>    <br>
>    function! MyFunction(file_path)<br>
>    &emsp; eval execute("edit " .. a:file_path)<br>
>    function<br>

Refer to `:h function()` for reference.

*   **Default**<br>
    `File is opened in a preview window`<br>

-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----


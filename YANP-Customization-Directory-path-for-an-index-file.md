-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----

*   **What to customize**<br>
    How  a directory path for an index file will be determined.<br>     


*   **How to customize**<br>
    Define `g:YANP_GetPathForIndexFile` variable in your `vimrc`. It should be initialized with a `Funcref` to a function that determines the path. It should accept variable argument list `...` and return a path after calling `YANP_CorrectPathIfNeeded()` with the path as an argument. This function will make [this feature](https://github.com/boson-joe/YANP/wiki/YANP-Customization-path-absolute-or-not) work. Please note that your function will be called with one argument, that would be a name of a directory where an index file will be placed.<br>

*   **Customization example**<br>

>    let g:YANP_GetPathForIndexFile = function('MyFunction')<br>
>    <br>
>    function! MyFunction(dir_name)<br>
>    &emsp; let l:path = expand("%:p:h") .. '/' .. a:dir_name .. '/' .. g:YANP_index_page_name<br>
>    &emsp; return YANP_CorrectPathIfNeeded(l:path)<br>
>    function<br>

Refer to `:h function()` for reference.

*   **Default**<br>
    `Chosen directory inside a directory of a current file`<br>

-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----


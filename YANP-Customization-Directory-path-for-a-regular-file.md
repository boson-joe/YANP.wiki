-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----

*   **What to customize**<br>
    How  a directory path for a regular file will be determined.<br>     


*   **How to customize**<br>
    Define `g:YANP_GetDictPathForUrl` variable in your `vimrc`. It should be initialized with a `Funcref` to a function that determines the path. It is desirable to make a function accept variable argument list `...` and return a path after calling `YANP_CorrectPathIfNeeded()` with the path as an argument. This function will make [this feature](https://github.com/boson-joe/YANP/wiki/YANP-Customization-path-absolute-or-not) work. <br>

*   **Customization example**<br>

>    let g:YANP_GetDictPathForUrl = function('MyFunction')<br>
>    <br>
>    function! MyFunction(...)<br>
>    &emsp; let l:path = expand("%:p:h")<br>
>    &emsp; return YANP_CorrectPathIfNeeded(l:path)<br>
>    function<br>

Refer to `:h function()` for reference.

*   **Default**<br>
    `File is deemed to be in a directory of a current file`<br>

-----
[Back to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-yanp-behavior)

-----


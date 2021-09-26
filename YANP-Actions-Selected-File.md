-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----

+   **What it does**: <br>
    Shows a directory browser to choose a file from, and asks syntax plugin to insert a link to this file into the text.<br>

+   **Defaults**: <br>
    The directory browser is opened (implemented on the basis of popup menus).<br>
    If the user chooses a file, a path to this file is inserted, if the user closes the menu, nothing happens.<br>
    No file is created.<br>

+   **Customization**: <br>
    [Full or short home directory](https://github.com/boson-joe/YANP/wiki/YANP-Customization-path-absolute-or-not).<br>

+   **What to remap**: <br>
    `<Plug>YanpSelectedPath`<br>

+   **Default remaps**: <br>
    `:nmap <leader>ys <Plug>YanpSelectedPath`
    `:vmap <leader>ys <Plug>YanpSelectedPath`

+   **NOTA BENE**: <br>
    This feature will fail with an error if your Vim doesn't support popup menus. You can check it by typing `echo has('popupwin')` in command line - it will display `1` if popups are supported.

+    **Usage Example**: <br>
     ![selected_file](https://user-images.githubusercontent.com/85287376/134813754-a4ca4b72-bb23-40ae-a78b-fe369a6d9911.gif "example of a selected file usage")

-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----
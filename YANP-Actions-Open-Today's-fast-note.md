-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----

+   **What it does**: <br>
    Opens today's fast note in a preview window.<br>

+   **Defaults**: <br>
    If there is a file for today's fast note, then it is opened in a preview window and current time is appended to it. The cursor is positioned at the end of the file.<br>
    if the file is not present in the fast notes dictionary, it is created with a current date as a name.<br>

+   **Customization**: <br>
    [How to open a fast note](https://github.com/boson-joe/YANP/wiki/YANP-Customization-How-to-open-a-fast-note), 
    [Fast notes directory name](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Fast-notes-directory-name), 
    [Fast notes name format](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Fast-notes-name-format).<br>

+   **What to remap**: <br>
    `<Plug>YanpFastNote`<br>

+   **Default remaps**: <br>
    `:nmap <leader>yf <Plug>YanpFastNote`
    `:vmap <leader>yf <Plug>YanpFastNote`

+   **NOTA BENE**: <br>
    This feature will fail with an error if your Vim doesn't support quickfix. You can check it by typing `echo has('quickfix')` in command line - it will display `1` if quickfix is supported. See [how to customize]() this behavior.

+    **Usage Example**: <br>
     ![fast_note](https://user-images.githubusercontent.com/85287376/134813819-cd84714a-d198-4d27-8c5c-496f76b84d2b.gif "example of a fast note usage")

-----
[Back to User Guide](https://github.com/boson-joe/YANP/wiki/YANP-User-Guide#actions)

-----
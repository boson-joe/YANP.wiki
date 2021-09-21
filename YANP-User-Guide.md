YANP User Guide
===============

[Go to main page](https://github.com/boson-joe/YANP/wiki)<br>
[Go to Customization Guide](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide).

This is a user guide to the [**YANP**](https://github.com/boson-joe/YANP) Vim plugin.

-----

Table of contents
+ [At the very beginning]()
+ [Actions]()
+ [Remaps]()

-----

At the very beginning
---------------------

There are a few things that you need to do to after you [installed]() the plugin and before you started using it:
    * install a plugin responsible for syntax formatting and allow YANP integration if such a plugin requires ([here is]() a list of plugins that are known to work with YANP);
    * (optional) [customize](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide) YANP to your liking;
    * [update]() YANP.

Perfect!


Actions
-------

There is a number of things YANP provides functionality for. For ease of reading they are divided into the following categories:

1) Links insertion and files creation.
    * Regular files.<br>

    **What it does**: <br>
    Creates a regular file and asks syntax plugin to insert a link to it into the text.<br>

    **Defaults**: <br>
    The `file is created` in a directory of currently opened file.<br>
    The `file's name` is a text selected by the user. <br>
    The file is created with the following `contents`: file name, link to index file of the file's directory, link to date of creation. <br>
    A link to the newly created file is inserted into the text.<br>

    **Customization**: <br>
    [Path of file's directory](), [file`s contents]().<br>

    **What to remap**: <br>
    `<Plug>YanpRegularFile`<br>

    **Default remaps**: <br>
    `:nmap <leader>yr <Plug>YanpRegularFile`
    `:vmap <leader>yr <Plug>YanpRegularFile`


    * Index files.<br>

    **What it does**: <br>
    Creates an index file and a new sub-directory and asks syntax plugin to insert a link to it into the text.<br>

    **Defaults**: <br>
    The `directory` with the selected text as a name `is created` in a directory of currently opened file.<br>
    The `index file` with a name `index.yanp` is created in a new directory.<br>
    The file is created with the following `contents`: topic (the created sub-directory name), link to index file of the upper sub-directory, link to main index file, date of file creation. <br>
    A link to the newly created file is inserted into the text.<br>

    **Customization**: <br>
    [Path of sub-directory's directory](), [file`s contents](), [index file name]().<br>

    **What to remap**: <br>
    `<Plug>YanpIndexFile`<br>

    **Default remaps**: <br>
    `:nmap <leader>yd <Plug>YanpIndexFile`
    `:vmap <leader>yd <Plug>YanpIndexFile`


    * Image files.<br>

    **What it does**: <br>
    Creates a directory for images and asks syntax plugin to insert a link to image file into the text.<br>

    **Defaults**: <br>
    The `directory` with the name 'Img' `is created` in a directory of currently opened file.<br>
    A link to the file with a selected text as a name and newly created sub-directory and a directory is inserted into the text.<br>
    No image file is created.<br>

    **Customization**: <br>
    [Path of sub-directory for images]().<br>

    **What to remap**: <br>
    `<Plug>YanpImage`<br>

    **Default remaps**: <br>
    `:nmap <leader>yi <Plug>YanpImage`
    `:vmap <leader>yi <Plug>YanpImage`

-----

[Go up]()

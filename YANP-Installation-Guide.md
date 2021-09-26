YANP installation guide
=======================

[Go to main page](https://github.com/boson-joe/YANP/wiki)

This is a guide on installation of [YANP](https://github.com/boson-joe/YANP) Vim plugin.

Table of Contents
-----------------

* [Requirements](https://github.com/boson-joe/YANP/wiki/YANP-Installation-Guide#requirements)
* [Manual](https://github.com/boson-joe/YANP/wiki/YANP-Installation-Guide#manual)
* [Plugin manager](https://github.com/boson-joe/YANP/wiki/YANP-Installation-Guide#plugin-manager)

Requirements
-----------
To make sure the plugin works properly, we suggest you to check that your Vim has version 8.2 or higher (`:echo v:version >= 802` should print out 1). The plugin won't enforce this restriction though.<br>
Please note, that some features ([this](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Selected-File) and [this](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Open-Today's-fast-note) ones) impose other requirements that doesn't cast an impact on other functionality of the plugin.<br>

NOTA BENE. Please note that additional installation of syntax formatting plugin is needed to have links inserted into the text. Please see justification and list of known plugins [here](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Guide#customizing-syntax-formatting-plugin).


Manual
------

You can install the plugin by simply putting the files of the plugin in `plugin/` directory in your `.vim/` directory. One of the commands that could be used is `wget`. Type this in your terminal:

> wget https://github.com/boson-joe/YANP/blob/master/plugin/yanp.vim

To have documentation, do the same with files in `doc/` directory - you need to put them into `doc/` directory in your `.vim/` directory.

Plugin manager
--------------

You may find plugin managers convenient to install and manage plugins you want in your Vim, including **YANP**.

[**vim-plug**](https://github.com/junegunn/vim-plug)

If you are using **vim-plug** plugin manager, refer to their manual [here](https://github.com/junegunn/vim-plug#usage).

[**Vundle**](https://github.com/VundleVim/Vundle.vim)

If you are using **Vundle** plugin manager, refer to their manual [here](https://github.com/VundleVim/Vundle.vim#quick-start).

[**Pathogen**](https://github.com/tpope/vim-pathogen)

If you are using **Pathogen** plugin manager, refer to their manual [here](https://github.com/tpope/vim-pathogen#installation).

-----
[Go up](https://github.com/boson-joe/YANP/wiki/YANP-Installation-Guide#yanp-installation-guide)
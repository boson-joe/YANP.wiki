YANP Integration Guide
======================

[Go to main page](https://github.com/boson-joe/YANP/wiki)<br>
[Go to Development](https://github.com/boson-joe/YANP/wiki/YANP-Development#yanp-development).

This is a user guide to the [**YANP**](https://github.com/boson-joe/YANP) Vim plugin.

-----

Table of contents
+ [Description]()
+ [Actions]()

-----

Description
-----------

This page is dedicated for developers of Vim plugins that facilitate syntax formatting who want their plugins to work with YANP. For this purpose YANP provides API that allow access to its features. Below are the steps that should be implemented, with suggestions of usage.

Check if YANP is loaded
-----------------------

Before starting integration, your plugin shall check if YANP is sourced and, if not, source it. <br>
To check if YANP is loaded the following variable can be checked:<br>
`g:YANP_plugin_is_loaded`<br>

Here is a suggestion of a code that may be used:

    if !exists(g:YANP_plugin_is_loaded) || !g:YANP_plugin_is_loaded
       eval SourceYanp()
    endif

    function! SourceYanp()
        let l:scriptnames_output = ''
        redir => l:scriptnames_output
        silent scriptnames
        redir END

        let l:ret = 0
        for l:line in split(l:scriptnames_output, "\n")
            if l:line =~ '\S'
               let l:name = substitute(l:line, '.\+:\s*', '', '')
               if -1 != match(l:name, "yanp.vim")
                   execute "source "..l:name
                   let l:ret = 1
                   break
               endif
            endif
        endfor
        unlet l:scriptnames_output
        unlet l:name 

        return l:ret
    endfunction

  





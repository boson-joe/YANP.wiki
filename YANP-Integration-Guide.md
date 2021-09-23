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

Communication protocol
----------------------
1) Syntax plugin does text manipulation as a user requested. <br>
It is done first as the end of such manipulation and, thus, the moment when a link to a desired file (and its' path) is determined can be delayed relative to the moment when the user requested the operation. YANP can proceed with its's actions only when the path is known. <br>
This also means that, to distinguish between operation done for itself and for YANP, the syntax plugin should implement a part of YANP's user interface as described below.  
2) When a syntax plugin finished its formatting as user required, it should send a message to YANP communicating the link that was inserted.
3) Syntax plugin should also define some functions for YANP so YANP can ask the plugin to transform a ready made path into a link.


Messages to YANP
----------------

YANP can communicate with syntax plugins via 'mediator' OPP pattern. There are several classes that are available for use:<br>

##### g:YANP_syntax_mediator<br>

The class responsible for maintenance of communication protocols. An instance of the class should be obtained via `Instance()` method.<br>

It has the following interface:<br>
`Instance()` - get a persistent instance of the class;<br>
`GetCorrectKey(path type)` - get a correct key to distinguish different YANP actions. Path type is a string, that is one of the [path types]();<br>
`RegisterAsSubject(subject)`- register instance of [g:YANP_subject]() class;<br>
`UnregisterSubject(subject)`- unregister instance of [g:YANP_subject]() class;<br>
`SubjectAction(key)` - make a particular subject associated with the key do its action. For correct keys see [g:YANP_syntax_mediator]().GetCorrectKey();<br>


##### g:YANP_subject<br>
The class is responsible for sending messages from syntax plugin to YANP. An instance of the class should be obtained via `New()` method.

It has the following interface:<br>
`New(registry_key, GetStateFuncRef)` - get a unique instance of the class. For correct key see [g:YANP_syntax_mediator]().GetCorrectKey(), for correct FuncRef see [g:YANP_subject]().GetState();<br>       
`Notify()` - notify its' observer;<br>
`SaveState()` - save contents that its' observer will take after getting notified;<br>
`GetState(...)` - virtual method that will get something to save from syntax plugin. `Shall be provided to the subject upon its creation`;<br>
`ChangeObserver(new_key)` - change its' observer. For correct key see [g:YANP_syntax_mediator]().GetCorrectKey()<br>


YANP distinguishes between several types of files, thus requesting a syntax plugin to send different type of messages.


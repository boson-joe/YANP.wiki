YANP Integration Guide
======================

[Go to main page](https://github.com/boson-joe/YANP/wiki)<br>
[Go to Development](https://github.com/boson-joe/YANP/wiki/YANP-Development#yanp-development).

This is a integration guide to the [**YANP**](https://github.com/boson-joe/YANP) Vim plugin.

-----

Table of contents
+ [Description](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#description)
+ [Check if YANP is loaded](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#check-if-yanp-is-loaded)
+ [Communication protocol](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#communication-protocol)
+ [Messages to YANP](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#messages-to-yanp)
+ [Path Types](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#path-types)
+ [User Interface implementation](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#user-interface-implementation)
+ [Some variables to define for YANP](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#some-variables-to-define-for-yanp)
+ [How to do it exactly](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#how-to-do-it-exactly)

-----

Description
-----------

This page is dedicated for developers of Vim plugins that facilitate syntax formatting, who want their plugins to work with YANP. For this purpose YANP provides API that allow access to its features. Below are the steps that should be implemented, with suggestions of usage.<br>

P.S. If you find something of below to be convoluted, refer to the [How to do it exactly](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#how-to-do-it-exactly) section of this guide to find a code snippet that can be used as a basic example of how integration could be made.


Check if YANP is loaded
-----------------------

Before starting integration, your plugin shall check if YANP is sourced and, if not, source it. <br>
To check if YANP is loaded the following variable can be used:<br>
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
It is done first as the end of such manipulation and, thus, the moment when a link to a desired file (and its' path) is determined can be delayed relative to the moment when the user requested the operation. YANP can proceed with its' actions only when the path is known. <br>
This also means that, to distinguish between operation done for itself and for YANP, the syntax plugin should implement a part of YANP's user interface as described below.  
2) When a syntax plugin finished its formatting as user required, it should [send a message](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#messages-to-yanp) to YANP communicating the link that was inserted.<br>

Syntax plugin should also [define a couple of functions](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#some-variables-to-define-for-yanp) for YANP so YANP can ask the plugin to transform a ready made path into a link.


Messages to YANP
----------------

YANP can communicate with syntax plugins via `mediator` OOP pattern. There are several classes that are available for this purpose:<br>

##### g:YANP_syntax_mediator<br>

The class is responsible for maintenance of communication between a syntax plugin and YANP. An instance of the class should be obtained via `Instance()` method.<br>

It has the following interface:<br>
`Instance()` - get a single instance of the class;<br>
`GetCorrectKey(path type)` - get a correct key to distinguish different YANP actions. Path type is a string, that is one of the [path types](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#path-types);<br>
`RegisterAsSubject(subject)`- register instance of [g:YANP_subject](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_subject) class;<br>
`UnregisterSubject(subject)`- unregister instance of [g:YANP_subject](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_subject) class;<br>
`SubjectAction(key)` - make a particular subject associated with the key do its action. For correct keys see [g:YANP_syntax_mediator](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_syntax_mediator).GetCorrectKey();<br>


##### g:YANP_subject<br>
The class is responsible for sending messages from syntax plugin to YANP. An instance of the class should be obtained via `New()` method.

It has the following interface:<br>
`New(registry_key, GetStateFuncRef)` - get a unique instance of the class. For correct key see [g:YANP_syntax_mediator](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_syntax_mediator).GetCorrectKey(), for correct FuncRef see [g:YANP_subject](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_subject).GetState();<br>
`GetState()` - virtual method that returns a link after. **Shall be provided to the subject upon its creation**;<br>
`ChangeObserver(new_key)` - change its' observer. For correct key see [g:YANP_syntax_mediator](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_syntax_mediator).GetCorrectKey()<br>

Syntax plugin should first get an instance of `g:YANP_syntax_mediator`, then create instances `g:YANP_subject` for each of [path types](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#path-types). After a syntax plugin finished processing a user's inquiry it should save inserted link in a way that [g:YANP_subject](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide/_edit#gyanp_subject).GetState() can get access to it. After that, [g:YANP_syntax_mediator](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_syntax_mediator).SubjectAction() shall be called with a [path type](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#path-types) of the action that have been done.<br>

A slight variation can be made in a above mentioned procedure. Instead of creating several instances of `g:YANP_subject` for each of [path types](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#path-types), it is possible to have only one instance of  `g:YANP_subject` and change a YANP action it is responsible for via [g:YANP_subject](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#gyanp_subject).ChangeObserver(). It is rather a workaround just in case distinguishing between different subjects is not possible. 


Path Types
----------

YANP distinguishes between several situations when a link is needed to be generated by syntax plugin. For each of these situations there is a concrete observer registered with `g:YANP_syntax_mediator` that should be notified by `g:YANP_subject` instance. These situations are the following:<br>
[Regular](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Regular-File),<br>
[Image](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Image-File),<br>
[Index](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Index-File),<br>
[Selective](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Selected-File).<br>


User Interface implementation
-----------------------------

YANP maintains a certain structure for a user interface, and a part if this interface should be implemented by a syntax plugin. Each situation from [this list](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#path-types) has a mapping that should be used by a syntax plugin.<br>
In addition, before determining an exact link for a particular file, a syntax plugin shall ask YANP to give it a path of a directory where this file shall be put.<br>

`g:YANP_access_facade` class shall be use to get an access to functions that determine above mentioned paths.

It has the following interface:<br>
`Instance()` - get a single instance of the class;<br>
`GetRefToDictPathForRegFile()` - get a FuncRef to a function that does [this](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Directory-path-for-a-regular-file);<br>
`GetRefToDictPathForImg()`- get a FuncRef to a function that does [this](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Directory-path-for-an-image);<br>
`GetRefToPathForIndexFile()` - get a FuncRef to a function that does [this](https://github.com/boson-joe/YANP/wiki/YANP-Customization-Directory-path-for-an-index-file);<br>
`GetRefToPathSelectorGetter()` - get an instance of a class responsible for [this feature](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Selected-File).<br> 

Each situation from [this list](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#path-types) but [this situation](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Selected-File) can be implemented in the same way:<br>
1) Get a FuncRef as described above;<br>
2) Determine what text a user selected and use it as a file or directory name;<br>
3) Create a link to such a file and insert it into a text;<br>
4) When ready [send a message](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#messages-to-yanp) to YANP.<br>

[This situation](https://github.com/boson-joe/YANP/wiki/YANP-Actions-Selected-File) is different a bit, because a path to the file is selected by a user via a menu or some similar way. Thus the actions of a syntax plugin shall be delayed until a user have selected a file. YANP uses a callbacks to handle this situation. It could be implemented in a following way:<br>
1) Write a callback function, that:
    * is a `dict` function;
    * gets and access to a path via `self.selection` variable,
    * does other stuff described by the regular procedure described above.
2) Give this callback to YANP.<br>
    It can be done with the following code (yes, we kinda ask you to believe us without much of an explanation done from our side, it won't give you much of a useful information anyways):<br>

    `let g:YANP_path_selector.New(function('CALLBACK_FUNCTION'), g:YANP_access_facade.Instance().GetRefToPathSelectorGetter())`<br>
    `eval l:action.MakeAction()`

3) YANP will handle a path selection done by a user and call your callback.


Some variables to define for YANP
---------------------------------

That is required for YANP's smooth operation to define the following variables in a syntax plugin:<br>

`g:YANP_GetRegularLinkToThis`<br>
This should be initialized with a FuncRef to a function that accepts as a single argument - an absolute path to a file as a string and then transforms it to the regular link in accordance with syntactic rules of the language the plugin is following. This link (a string) shall be returned.<br>


How to do it exactly
--------------------

"So, once again, how to do it exaclty?". Good question. Here is a snippet of a code that can be used as an example.

    function! IntegrateYANP() dict
        if !exists(g:YANP_plugin_is_loaded) || !g:YANP_plugin_is_loaded
            eval SourceYanp()
        endif

        let l:mediator = g:YANP_syntax_mediator.Instance()

        let l:regular_subject = g:YANP_subject.New(l:mediator.GetCorrectKey('Regular'),
                    \function('GetLinkForSubject'))
        let l:image_subject   = g:YANP_subject.New(l:mediator.GetCorrectKey('Image'),
                    \function('GetLinkForSubject'))
        let l:index_subject   = g:YANP_subject.New(l:mediator.GetCorrectKey('Index'),
                    \function('GetLinkForSubject'))
        let l:select_subject  = g:YANP_subject.New(l:mediator.GetCorrectKey('Selective'),
                    \function('GetLinkForSubject'))

        eval l:mediator.RegisterAsSubject(l:regular_subject)
        eval l:mediator.RegisterAsSubject(l:image_subject)
        eval l:mediator.RegisterAsSubject(l:index_subject)
        eval l:mediator.RegisterAsSubject(l:select_subject)
    
        eval InitYANPCommands()
        eval InitYANPVariables()
    endfunction

    function GetLinkForSubject()
        return g:link_that_was_just_inserted
        " everybody, chill, global variable is just for a demonstration purpose!
    endfunction

    function InitYANPCommands()
        vnoremap <Plug>YanpRegularFile :<c-u>call HandleRegularLink(visualmode())<cr>
        nnoremap <Plug>YanpRegularFile :set operatorfunc=HandleRegularLink<cr>g@

        ...

        vnoremap <Plug>YanpSelectedPath :<c-u>call HandleSelectedLink(visualmode())<cr>
        nnoremap <Plug>YanpSelectedPath :set operatorfunc=HandleSelectedLink<cr>g@
    endfunction

    function InitYANPVariables()
        let g:YANP_GetRegularLinkToThis = function("GetRegularLink")
    endfunction

    function GetRegularLink(file_path)
        return SomeFunctionThatTransformsPathIntoLink(a:file_path)
    endfunction

    function HandleRegularLink(type)
        let l:DictPathGetter = g:YANP_access_facade.Instance().GetRefToDictPathForImg()
        let l:file_name      = SomeFunctionToGetUserSelection(a:type)
        let l:path           = l:DictPathGetter()..'/'..l:file_name

        let l:link = SomeFunctionToInsertLink(l:path, l:file_name)
        let g:link_that_was_just_inserted = l:link
        
        let l:mediator = g:YANP_syntax_mediator.Instance()
        eval l:mediator.SubjectAction(l:mediator.GetCorrectKey('Regular'))
    endfunction

    function HandleSelectedLink(type)
        let g:YANP_path_selector.New(function('HandleSelectedLink_Callback', [a:type]), 
            \g:YANP_access_facade.Instance().GetRefToPathSelectorGetter())
        eval l:action.MakeAction()
    endfunction

    function HandleSelectedLinkCallback(type)
        let l:file_name      = SomeFunctionToGetUserSelection(a:type)
        let l:path           = self.selection

        let l:link = SomeFunctionToInsertLink(l:path, l:file_name)
        let g:link_that_was_just_inserted = l:link
        
        let l:mediator = g:YANP_syntax_mediator.Instance()
        eval l:mediator.SubjectAction(l:mediator.GetCorrectKey('Selective'))
    endfunction

----

You can [write the devs](https://github.com/boson-joe/YANP/wiki/YANP-Contacts) in case you have any further questions.

-----
[Go up](https://github.com/boson-joe/YANP/wiki/YANP-Integration-Guide#yanp-integration-guide)
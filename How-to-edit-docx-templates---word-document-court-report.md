<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [❗❗❗Heads Up❗❗❗](#heads-up)
- [Environment](#environment)
- [Previous work:](#previous-work)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Word document templates are handled by the gem [sablon](https://github.com/senny/sablon)  
Sablon looks for mergefields in word documents for instructions.

To make a mergefield go to insert>quick parts>field. This is in microsoft office 2007. I'm sure later versions have something similar.
![mergefield location](https://raw.githubusercontent.com/rubyforgood/casa/main/doc/wiki-images/mergefield_location.png)  

Then this window pops up. Select "Mergefield" then click "Field Codes".  
![field menu](https://raw.githubusercontent.com/rubyforgood/casa/main/doc/wiki-images/field_menu.png) 

Sablon instructions go in this text box  
![code text field](https://raw.githubusercontent.com/rubyforgood/casa/main/doc/wiki-images/field_alt_form.png)

To access mergefields easier, fields can be added to the quick access toolbar by right clicking it.  
![right click menu](https://raw.githubusercontent.com/rubyforgood/casa/main/doc/wiki-images/quick_access_mergefield.png)  
and it will appear in the menu top left  
![top left menu](https://raw.githubusercontent.com/rubyforgood/casa/main/doc/wiki-images/bookmark_location.png)

### ❗❗❗Heads Up❗❗❗
Editing merge field text surrounded by `<<>>` does not change the instruction in the mergefield  
It is possible to have an invisible mergefield containing no text at all  
![default mergeview look](https://raw.githubusercontent.com/rubyforgood/casa/main/doc/wiki-images/doc_view_look.png)  
To toggle seeing actual mergefields text press `alt` + `f9`  
![toggled mergeview look](https://raw.githubusercontent.com/rubyforgood/casa/main/doc/wiki-images/code_view.png)
  
**Also**  
Sometimes syntax errors aren't detected by sablon and the document generated from the template comes out incorrectly. It's best to only add 1 or 2 instructions at a time then test.

### Environment
Microsoft Office 2007 is the earliest version supporting .docx files

### Previous work:

1. https://github.com/rubyforgood/casa/issues/2265
1. https://github.com/rubyforgood/casa/pull/1942
1. https://github.com/rubyforgood/casa/issues/1826


https://github.com/rubyforgood/casa/wiki/How-to-edit-docx-templates 
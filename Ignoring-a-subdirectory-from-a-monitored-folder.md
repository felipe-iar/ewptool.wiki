By default, EWPtool will traverse all selected source folders and populate the project accordingly.

Starting from EWPtool 4.2.4, any monitored subdirectory containing an empty file named `.ewptoolignore` will not be monitored (e.g., upon rescanning of the selected folders).

Eliminating the `.ewptoolignore` file from a monitored subdirectory will make it become detectable by EWPtool.

>__Note__ The file `.ewptoolignore` applies to a single subdirectory. If the subdirectory contains deeper levels, those can still being detected. In the example below:
> ```
>Folder_1/source.c
>Folder_1/source.h
>Folder_2/.ewptoolignore
>Folder_2/source.c
>Folder_2/source.h
>Folder_2/SubFolder2/source.c
>Folder_2/SubFolder2/source.h
>```
>`SubFolder2` will still be detected unless a file `Folder_2/SubFolder2/.ewptoolignore` exists.
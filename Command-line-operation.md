EWPtool can be used directly from the command line (e.g., "Command Prompt" or "PowerShell") for operating over an existing project file (`*.ewp`). 

## Usage
The syntax for using EWPtool from the command line is:
```
EWPtool.exe -p <\path\to\project-dir> -n <project-name> -c <configuration-name> [OPTIONS]
```

The required parameters are:

| Required parameters  | Description                                                             | Required version | Observation
| -                    | -                                                                       | -                | -
| `-p`                 | Full path to the Project Directory ([`$PROJ_DIR$`](Glossary#proj_dir))  | 4.2.0+           | REQUIRED
| `-n`                 | Project Name ([`$PROJ_FNAME$`](Glossary#proj_fname))                    | 4.2.0+           | REQUIRED
| `-c`                 | Configuration name ([`$CONFIG_NAME$`](Glossary#config_name))            | 4.2.0+           | REQUIRED

The options and their defaults (__`*`__) are:

| Options   | Description                                            | Accepted values          | Required version      | Observation
| -         | -                                                      | -                        | -                     | -
| `-f`      | Force folder selection                                 | `true`/__`false*`__      | 4.2.0+                |
| `-i`      | Populate the project tree with all found headers files | `true`/__`false*`__      | 4.2.7+                | __(*new)__
| `-l`      | Enable logging                                         | `true`/__`false*`__      | 4.2.0+                |

>[!NOTE] 
> When executed without the required parameters, the following Information Window will show:
>
>![image](https://github.com/IARSystems/ewptool/assets/54443595/313acabb-5287-441c-b1cd-356b52f34695)

> [!TIP]
> Refer to [Customizing menu entries in the IDE](Customizing-menu-entries-in-the-IDE) for changing the default options when operating from the IDE.
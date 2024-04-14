Each time EWPtool is invoked from the __Tools__ menu in the IDE and a folder is selected, it saves the selection to [`$PROJ_DIR$`](Glossary#proj_dir)/settings/[`$PROJ_FNAME$`](Glossary#proj_fname).cfg.

For example:
```xml
<?xml version="1.0"?>
<EWPtool>
  <selectedPath>$PROJ_DIR$\firstly_selected_folder</selectedPath>
  <selectedPath>$PROJ_DIR$\a_folder_selected_when_executing_it_a_second_time</selectedPath>
  <selectedPath>$PROJ_DIR$\..\..\TheThirdTimeIsACharm</selectedPath>
</EWPtool>
```

>[!NOTE]
>Adding folders to the be monitored by EWPtool is a one-way operation. The configuration file is human-readable and can be manually edited for removal of any `<selectedPath>` entries that later became undesired.
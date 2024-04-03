Starting from 4.2.0, when using EWPtool directly from the IDE, a log file is generated automatically under:
```
$PROJ_DIR$/settings/$PROJ_FNAME$.log
```

While this log can be useful for diagnosing problems, there might be a particular need to disable it. To disable the automatic log generation, edit `common/config/EWPtool.menuitems` and use the following:
```xml
<?xml version="1.0" encoding="iso-8859-1"?>

<tools>
	<item>
		<label>Select source folder...</label>
		<cmd>"$EW_DIR$\common\bin\EWPtool.exe"</cmd>
		<args>-p "$PROJ_DIR$" -n "$PROJ_FNAME$" -c "$CONFIG_NAME$" -f true -l false</args>
		<initdir>$PROJ_DIR$</initdir>
		<availability>0</availability>
		<prompt>0</prompt>
		<redirect>0</redirect>
	</item>
	<item>
		<label>Rescan selected source folder(s)</label>
		<cmd>"$EW_DIR$\common\bin\EWPtool.exe"</cmd>
		<args>-p "$PROJ_DIR$" -n "$PROJ_FNAME$" -c "$CONFIG_NAME$" -l false</args>
		<initdir>$PROJ_DIR$</initdir>
		<availability>0</availability>
		<prompt>0</prompt>
		<redirect>0</redirect>
	</item>
</tools>
```

> [!NOTE]
> Refer to [Command line operation](Command-line-operation) for all the command line options.


When building a project in the IDE (<kbd>F7</kbd>) the build log window will, by default, filter out the command lines, only showing `warnings` and `errors`:

![image](https://github.com/IARSystems/project-migration-tools/assets/54443595/163b28a0-fdc4-4c5f-96b6-750bad0e0386)

The filter level for the build log window can be adjusted to show __All__ the command lines (via context menu):

![image](https://github.com/IARSystems/project-migration-tools/assets/54443595/02c766b8-e1e7-4180-9a40-7b1000d71003)

So that the command lines used to build an application can be __copied__ to a customized build script:

![image](https://github.com/IARSystems/project-migration-tools/assets/54443595/9d6a4b8b-8031-4788-8800-c4d806b816c2)

>[!NOTE]
>The Build window's context menu can also be used to select _live logging_ (__Live Log to File__) for later use.

The unfiltered Build Log window (or a build log file) reveals the options used by the underlying tools to build an `*.ewp` project.
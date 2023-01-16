# Special files !
`/boot/`

Folder used for run scripts and other thing on boot !
***

`/etyc/jsv.conf`

Json file used to configure the system !

Example
```json
{
   "Kernel" : {
      "document.title" : "A title for Kernel !",
      "var Test" : "The varible test !",
   },
   "Shell" : {
      "Software" : "Modify the Software value !",
   }
}
```

# Files prefix
`#`
Used for hidden a file !

Example :
```
#Test.json
```

# Example file structure !

```
/
| System/
| | Command/
| | | ExampleCommand.cmd
| | Plugins/
| | | ExamplePlugin.js
| | OnBoot.js
```
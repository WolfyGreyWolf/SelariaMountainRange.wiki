# Special files !
`/System/OnBoot.json`

Json file used for run scripts and other thing on boot !

Example :
```json
{
   "Scripts" : ["/System/Example.js"]
}
```
***

`/System/Config.json`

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
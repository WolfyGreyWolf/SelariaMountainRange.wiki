# Special files !
`/System/OnBoot.json`
Json file used for run scripts and other thing on boot !

Example :
```
{
"Scripts" : ["/System/Example.js"]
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
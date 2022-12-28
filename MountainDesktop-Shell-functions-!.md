`Shell.ToggleStartMenu();`

Toggle the start menu state !
***
```js
Shell.CreateWindow({
    "Name" : "..." ,
    "Title" : "..." ,
    "Icon" : "..."
});
```

Create a window on the shell !
***
```js
Shell.SetContextMenuContent([{
        "Text" : "Example element !",
        "Event" : "parent.SetShell('SelariaDesktop');"
    },
    {
        "Text" : "Other element !",
        "Event" : "parent.document.location.href='/';"
}]);
```

Change the context menu content
***
> This function is brocken ! I have to fix it !
```js
Shell.InstallSoftware({
    'ID' : Identifiant ,
    'Title' : Software title ,
    'URL' : Software URL ( path ) ,
    'Icon' : Software icon ,
    'Start' : {
        'Title' : Start menu entry title ,
        'Author' : Software author
    }
});
```

Install a software on the computer !
***
```js
Shell.ShowNotification({
    "Title" : "..." ,
    "Text" : "..." ,
    "Event" : "..."
});
```

Show a notification on the desktop !
***
`Reload();`

Reload the shell !
***

`Software[ID_of_the_window].Controller`
Control the software ( Window content ) !
***

`Software[ID_of_the_window]`
Control the Window element !
***

```js
ChangeWorkspace(WorkspaceNumber);
```
Change the active workspace !
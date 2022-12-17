`Shell.ToggleStartMenu();`

Toggle the start menu state !
***
```
Shell.CreateWindow({
    "Name" : "..." ,
    "Title" : "..." ,
    "Icon" : "..."
});
```

Create a window on the shell !
***
```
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
```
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
```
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
### Softwares controls !

`Software[ID_of_the_window]`
Control the software ( Window content ) !

`Software[ID_of_the_window].Window`
Control the Window element !
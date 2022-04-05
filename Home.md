Welcome to the PatchNotesPluginPublic wiki!

# Getting started
First of all you need to create ```[PluginPath]/Settings/generate_patch_notes_settings.json```

# How to use
* Create configuration  
* Create category  
![image](https://user-images.githubusercontent.com/40473939/161756752-bb3b65b7-64c8-4b33-bcc8-4f05fbaf6a41.png)
* You can switch between different versions here  
![image](https://user-images.githubusercontent.com/40473939/161757160-b12e70bd-a998-4703-b163-8adca068dd6d.png)
* In each category you can create element with some notes about it  
![image](https://user-images.githubusercontent.com/40473939/161757569-6ef7f6d5-85ff-4a19-abba-bd0046f2a99c.png)
* When you end with your notes click ```Add``` button to modify .json file  
![image](https://user-images.githubusercontent.com/40473939/161757782-ae1e6c1a-f6c5-4b1b-bb17-f0dca2c70a95.png)



# Default settings
generate_patch_notes_settings.json by default contains this settings:
``` json
{
    "generatedFilesPath": "../../../../../../dev/PatchNotesProject/Plugins/PatchNotes/GeneratedFiles",
    "openAfterUpdate": true,
    "projectName": "PatchNotesProject",
    "pathToBackgroundImage": null,
    "pathToProjectLogo": null,
    "pathToTemplate": null,
    "patchNotesBackgroundColor": [ 0, 0, 0, 0.17000000178813934 ],
    "generationProgressBarColor": [ 0, 1, 0, 1 ]
}
```
```generatedFilesPath``` insert path relative to your project location
```projectName``` takes your project name as default
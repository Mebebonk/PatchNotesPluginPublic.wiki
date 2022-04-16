Welcome to the PatchNotesPluginPublic wiki!

# Getting started
First of all you need to create ```[PluginPath]/Settings/generate_patch_notes_settings.json```  
```generate_patch_notes_settings.json``` must be generated if you enable plugin and restart Unreal Engine editor

# How to use
[Video](https://youtu.be/aoe7a6HlVrQ)  
* Open Patch Notes by clicking on button in your editor toolbar  
![image](https://user-images.githubusercontent.com/40473939/162642127-b545d3e6-4266-49c8-b639-914d87f7d1c0.png)  
* Create configuration and type version   
* Create category and type name of category 
![image](https://user-images.githubusercontent.com/40473939/161756752-bb3b65b7-64c8-4b33-bcc8-4f05fbaf6a41.png)
* You can switch between different versions here  
![image](https://user-images.githubusercontent.com/40473939/161757160-b12e70bd-a998-4703-b163-8adca068dd6d.png)
* In each category you can create element with some notes about it  
![image](https://user-images.githubusercontent.com/40473939/161757569-6ef7f6d5-85ff-4a19-abba-bd0046f2a99c.png)
* When you end with your notes click ```Add``` button to modify .json file  
![image](https://user-images.githubusercontent.com/40473939/161757782-ae1e6c1a-f6c5-4b1b-bb17-f0dca2c70a95.png)
* You can generate preview page with all your notes by clicking ```Preview```  
![image](https://user-images.githubusercontent.com/40473939/161758287-5e7044b8-aacd-4a7e-9818-7677c2bac276.png)
![image](https://user-images.githubusercontent.com/40473939/161758351-21256262-9aff-4940-aba2-7270935eb72a.png)
* After you finish creating categories, elements, notes you can click ```Generate notes```  
![image](https://user-images.githubusercontent.com/40473939/161758530-710a2f7c-c562-4182-a22e-c527cb2768b1.png)  
Folder with generated files would look likes  
![image](https://user-images.githubusercontent.com/40473939/161758736-d8ea2363-438a-4745-85d1-fe6fa78fae55.png)  
Index.html would look likes  
![image](https://user-images.githubusercontent.com/40473939/161758894-69f0df81-9a60-4927-af3f-39082db564d1.png)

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
* ```generatedFilesPath``` insert path relative to your project location
* ```projectName``` takes your project name as default
* ```pathToBackgroundImage``` must be link to image
* ```pathToProjectLogo``` must be link to image
* ```pathToTemplate``` you can set path to your .json file with default settings to all new created configurations
# How to install Trikyta ?
You just need to press clone or download on the github page and choose download as ZIP
Extract it and there you go!

# Where to start ?
In the extracted ZIP, you will find this:<br />

![Engine directory](https://i.imgur.com/QbZLf7Z.png)

## Assets:
In assets folder, you can store all your resources (images, sprites, animations, maps, etc...)
You can create multiple assets folder..

## Scripts:
The scripts folder will contain all the scripts that you will create for your game
This is how the folder look inside:

![Scripts folder](https://i.imgur.com/2YQehAu.png)

### Config file:
In the config file you can configure your game settings like window size, window name, etc..<br/>
Config loads before any other script it even loads before engine start.<br/>
Keep in mind that config is a lua file.

An example of config.lua:<br/>
![](https://i.imgur.com/LlpyydI.png)

### Meta:
The meta will parse all your scripts in your scripts directory
Its your responsibility to put the scripts in meta!
The meta syntax is really simple it should be something like this:
> ScriptName.lua;<br />
> ScriptSubDirectory/other_script.lua;

Don't forget to add ';' at the end of each line!<br />

In the case of the meta file given above "**ScriptName.lua**" going to load first
and then "**ScriptSubDirectory/other_script.lua**" and so on and so forth till the end of the meta file.<br />

So be careful that "**ScriptName.lua**" uses function or variables that are defined in other_script.lua

With that being said your ready to start coding! See you next page.
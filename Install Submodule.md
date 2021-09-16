# Installing JESS using Git Submodules and keeping it updated

**This Method only works if your addon is using git for version control.**

## 1.  Open CMD to Addon Path
>Open a CMD or Window Terminal to your addons folder. either by using 
>
>"`cd path/to/addon`"
>or typing "`cmd`" into the file explorer path bar

## 2. Adding the Submodule
Use the Git statement:
```console
git submodule add -b current-release https://github.com/Eagle-One-Development/sbox-just-enough-soundscapes code/subfolder
```

>replace `code/subfolder` with your subfolder you want to use 
>
>**BE AWARE THAT it needs to be inside your code folder otherwise it won't compile**

This command will clone the JESS addon into the path specified at the end of the command.
if you made a mistake and want to move it use:
```console
git mv oldpath newpath
```
example usage: `git mv sbox-just-enough-soundscapes code/thirdparty/sbox-just-enough-soundscapes`


## 3. FGD and Asset Setup
Refer to the [Hammer](Hammer%20Setup) Page to learn how to setup the FGD and Asset File

## 4. Final
To keep the soundscape submodule updated it needs a extra command 

(please @Adesi in the sbox discord if there is a easier way to keep them updated so this page gets updated)

```console
git submodule update --remote
```
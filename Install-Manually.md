# Install JESS manually using the current-release branch

## 1. Download the right branch

On the main page of the git repository you can see `main` as a dropdown.
open that and select `current-release`

then click the green `Code` button and `Download ZIP`

## 2. Extract it to the right location

the right location to extract the folder inside of the ZIP is inside your addons `Code` folder.

so a example path would be: `sbox/Addons/{your addon}/code/sbox-just-enough-soundscapes-main`

i would recommend to make a subfolder in `code/` for dependencies.
so something like this:
`sbox/Addons/{your addon}/code/thirdparty/sbox-just-enough-soundscapes-main`

it is also possible to rename the folder to something smaller like `JESS` so the paths arent ridiculous long.
for example :
`sbox/Addons/{your addon}/code/thirdparty/JESS`


**it needs to be extracted inside the Code folder otherwise sbox won't compile JESS and it won't work. naming of folders is irrelevant unless its with illegal sbox characters. so no `. , /` in the path name**

## 3. FGD and Asset Setup
Refer to the [Hammer](Hammer-Setup) Page to learn how to setup the FGD and Asset File

## 4. Final
to keep the addon updated you need to redownload the current-release branch and redo the steps above eachtime an update to JESS happens.

thats why i personally recommend the submodules way even if its a bit more complicated and a lot more things can go wrong if unexperienced with git
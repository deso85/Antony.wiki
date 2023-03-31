# General information
On this site I describe how to setup a development environment to work with and on [Antony](https://github.com/deso85/Antony).

Antony is written in [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) and there are many ways to write code in that programming language. I personally am used to work with [Eclipse IDE](https://en.wikipedia.org/wiki/Eclipse_(software)) (short: Eclipse) (provided by the [Eclipse Foundation](https://www.eclipse.org/)) and will write this guide for that tool. If you want to use a different IDE you maybe can use some parts of this guide or you will find some other guides online.

On most of my systems I run Microsoft Windows as my main OS. Because of that there will be parts in this guide which have to be done different on other OSs.


# Download and install Eclipse
Eclipse can be downloaded [here](https://www.eclipse.org/downloads/).

When starting the installer you first have to choose which IDE you want to use. Please select "**Eclipse IDE for Java Developers**":

![eclipse_dev_selection](https://user-images.githubusercontent.com/18106134/229098399-e147a684-6671-4cbf-b618-82bba46b2caa.png)

After that you can use the default settings or change them if needed and click on "**INSTALL**":

![2023-03-31 12_39_46-Eclipse Installer](https://user-images.githubusercontent.com/18106134/229099551-8f93a03a-6316-4ddb-acc7-ccda829a5713.png)

When installation is finished you can close the installer by clicking the "**x**" in the top right corner or launch Eclipse (and close the installer) by clicking "**LAUNCH**":

![2023-03-31 12_47_56-Eclipse Installer](https://user-images.githubusercontent.com/18106134/229100951-dad3f6ec-ccb0-49a5-8f9a-c7ec0b47732b.png)

# First start of Eclipse
When starting Eclipse you will be asked where your workspace is located. You can use the default or change it if you want to. You will be asked on every start of Eclipse if you don't tick the checkbox to not get asked again:

![2023-03-31 13_06_23-Eclipse IDE Launcher](https://user-images.githubusercontent.com/18106134/229104324-8cd118dd-aac2-4eef-8984-083c5933a2e5.png)

The IDE will look empty like this after a fresh installation:

![clean_eclipse_install](https://user-images.githubusercontent.com/18106134/229105098-ddeb5e74-6f71-49d4-8d09-46899062c6b5.png)

_If you update Eclipse in the future you can get a warning that the workspace is used with a different version of eclipse. I had never an issue with the option to update the workspace._


# Import the project

To import the project click on "**Import projects...**" (1) or via **File > Import...**:

![1](https://user-images.githubusercontent.com/18106134/229106821-6be5d666-fa4d-4705-b720-a353550ca32b.png)

Choose "**Git > Projects from Git (with smart import)**" (2) and click on "**Next**" (3):

![2](https://user-images.githubusercontent.com/18106134/229110590-b7c45294-3239-40f4-bd8f-a6d3d3a53f35.png)

"**Clone URI**" (4) and click "**Next**" (5):

![3](https://user-images.githubusercontent.com/18106134/229110896-e4d21bba-8214-4d55-b9cf-7e2ac192b1e7.png)

Copy `https://github.com/deso85/Antony` _(or your own fork/project if you want to commit changes and not only store them on your local machine. But that is not part of this guide.)_ into **URI** (6), provide your credentials (7), tick "**Store in Secure Store**" if wanted and click "**Next**" (8):

![4](https://user-images.githubusercontent.com/18106134/229111477-0bfde432-2578-4025-ac7c-16f6be180dbd.png)

Choose "**Fetch all tags and their commits**" (9) and click "**Next**" (10):

![5](https://user-images.githubusercontent.com/18106134/229112049-70bf514e-effd-456a-8131-a97297ae706f.png)

Change settings if wanted. I go with the default settings and click "**Next**" (11):

![6](https://user-images.githubusercontent.com/18106134/229112708-f42a39c1-4a01-47a9-b788-dc63e47f21fe.png)

If you wanted to store your credentials you will be asked for a master password. After that you will be asked if you want to set password hints in case you forget the password. I choose "**Yes**" (12):

![7](https://user-images.githubusercontent.com/18106134/229113789-2702128d-2d45-446e-bfc0-18d6502f3dcf.png)

Provide questions and answers which (in best case) only you know (13) + (14). _Something like "Who was your best friend in school?"_. Click "**OK**" (15):

![8](https://user-images.githubusercontent.com/18106134/229114428-3b1f42cc-c9c9-45eb-9946-2771e58c44ad.png)

Use defaults and click "**Finish**" (16):

![9](https://user-images.githubusercontent.com/18106134/229114604-a7266092-8303-4b2f-b883-f265f6566358.png)

It will take a while to import the project and load all of it's dependencies. You can find the project on the left side of Eclipse inside the "**Package Explorer**":

![2023-03-31 14_03_12-eclipse-workspace - Eclipse IDE](https://user-images.githubusercontent.com/18106134/229115139-9086f231-87d5-48cd-9948-5cb63a9e45ef.png)

# View Git Staging

**Git Staging** can be used to see differences between local and downloaded files. Changes can be committed to Git repository if permissions are sufficient.

Click **Window > Show View > Other...**

![10](https://user-images.githubusercontent.com/18106134/229237455-968dcab9-b091-419e-a664-faf09933fe28.png)

Choose **Git > Git Staging** and click **Open**

![11](https://user-images.githubusercontent.com/18106134/229237482-f9b75e6d-ee3a-4adc-b09e-1530d9dcc6c7.png)

**Git Staging** is at the bottom of the IDE

![12](https://user-images.githubusercontent.com/18106134/229237507-4cc13ba4-cbb5-4615-9e81-ab229f968276.png)

# Antony Properties

Antony needs a properties file to work. Copy **Antony/src/main/resources/antony.properties.tpl** to **Antony/src/main/resources/antony.properties**

![13](https://user-images.githubusercontent.com/18106134/229239029-7da851d9-fa95-43df-a7e5-879a3ddc6d03.png)

All parameters can be changed but **bot.token** has to be changed. After registering a bot at discord you will get a token and you can always regenerate it. Antony uses this token to login into discord. The **flatfile.path** must be changed if you don't use the bot on Microsoft Windows.

![14](https://user-images.githubusercontent.com/18106134/229240564-f064a2d7-66f9-419a-af51-8ee747296311.png)

If you want to change parameters without compiling the bot you can copy the file to your local disc and start the bot with the parameter `-config`. Simply restart the bot after changing parameters. Be aware that parameters which are inside the compiled file will be overridden by this method.

_Example: `java -jar Antony.jar -config=C:\antony.properties`_
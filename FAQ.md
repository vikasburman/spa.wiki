__How to install this app?__
This app does not require any special steps to install. There are no dependencies on the OS, registry or like. You can just download the ZIP file from latest release, unzip it in any folder of your choice and depending on the platform you are in, run the corresponding shell script to run it. E.g., on Windows platform, double-click on spa-win.bat.

__How do I use this app?__
To know what all you can do and how to do that, check out (User's Guide)[https://github.com/vikasburman/spa/wiki/Help].

__I already have a previous version of the app. How do I upgrade it?__
Upgrade is as simple as overwriting the existing folder with new files in latest ZIP. Since it does not include any data file, your data files will never be overwritten. Additionally, you should follow install instructions (if any) in the release notes as well. Generally it will be to run another shell script which will take care of everything else.

__Where it stores all my information?__
All this information is stored in a plain text file that you can choose to store wherever you want. You can either use the "default" file which gets stored as "/data/spa.pjs" under the folder where you have installed the app. You can also store information in a specially named file that you can keep anywhere else (e.g., on a flash drive).

__How do I share information among multiple computers?__
Since for all obvious security reasons, this app *never* takes your data online in whatever format. You can share only by carrying your data file yourself on a flash drive OR if you want you can put it in your drop-box or sky-drive accounts. You can have application installed on multiple computers and having this file on flash drive lets you read/update this file on any computer. The best case is to have the application and data file on the same flash drive and carry it with you where-ever you want.

__Does it encrypt my information?__
By default, all your information is stored in plain text without any encryption, so anyone can see it if they get access to your file. BUT, you have an option to use standard and secure [AES algorithm](http://en.wikipedia.org/wiki/Advanced_Encryption_Standard) to encrypt all this information using your password itself. So only you who will know the password will be able to see decrypted information.

__How do I enable encryption?__
In Settings page, you can choose to enable encryption as 'Yes'. Save the changes and there you go. Your file is now encrypted. Try and open your data file (.pjs file) in notepad and you will see that although the format is readable, but the content is not.

__Does it need Internet?__
This app does not require Internet for all its basic functioning. However, if Internet is available, it can use it to show the icon of the website and allows you to navigate to the website from within (i.e., by clicking on the hyperlink). Additionally having Internet, you can also check for any available updates of this app. 

It does not transfer your data or any identification information ever.

__How can I run it?__
This app when opened directly in a browser (double-click on spa.html file), works in read-only mode, that means you cannot edit anything while in this mode. This is because browsers do not allow writing to the local file system for all security reasons. To enable editing, this app uses [node-webkit](https://github.com/rogerwang/node-webkit) app shells for Windows, Mac and Linux platforms. Depending upon the platform you are, you can use corresponding shell script. E.g, spa-win.bat for Windows OS.  When app is opened using any of these provided shell, it enables all the editing features as well.

**Note:** When running first time, you must run it using given shell script, so that it can create your default data file. 

__What is the default password of a new data file?__
Irrespective of whatever password you provide while creating a new data file, it gets reset to '1234'. This is intentional and to avoid mistakes. As soon as file is created, you can reset the password that you want on the settings page, which opens by default.

__Have more queries?__ 
Send me a mail at [me@vikasburman.com](mailto:me@vikasburman.com)
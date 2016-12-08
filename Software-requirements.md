To participate in this workshop, you will need access to the software described below.
In addition, you will need at least **1 Gb of free space** on your computer and a working internet connection.

* Bash and git (see installation instruction for different systems below)*
* [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc) 
* [Dendroscope version 3] (http://dendroscope.org)
* [Chrome](https://www.google.com/chrome/browser/desktop/index.html)


Make sure that you download and install the software correctly, and test if you are able to run the software. You might need to install additional software, such as [java](https://java.com/nl/download/), in order to run FastQC and Dendroscope.


*Bash is a commonly-used shell that gives you the power to work with large text files (such as sequencing files).

# Windows

[Video Tutorial](https://www.youtube.com/watch?v=339AEqk9c-8)

Download the Git for Windows [installer](https://git-for-windows.github.io/).
Run the installer and follow the steps bellow:
+ Click on "Next".
+ Click on "Next".
+ Keep "Use Git from the Windows Command Prompt" selected and click on "Next". If you forgot to do this programs that you need for the workshop will not work properly. If this happens rerun the installer and select the appropriate option.
+ Click on "Next".
+ Keep "Checkout Windows-style, commit Unix-style line endings" selected and click on "Next".
* Keep "Use Windows' default console window" selected and click on "Next".
* Click on "Install".
* Click on "Finish".
If your "HOME" environment variable is not set (or you don't know what this is):
Open command prompt (Open Start Menu then type cmd and press [Enter])
Type the following line into the command prompt window exactly as shown:

`setx HOME "%USERPROFILE%"`

Press [Enter], you should see SUCCESS: Specified value was saved.
Quit command prompt by typing exit then pressing [Enter]

This will provide you with both Git and Bash in the Git Bash program.

#Mac OS X

The default shell in all versions of Mac OS X is Bash, so no need to install anything. You access Bash from the Terminal (found in /Applications/Utilities). See the Git installation video tutorial for an example on how to open the Terminal. You may want to keep Terminal in your dock for this workshop.

[Video Tutorial](https://www.youtube.com/watch?v=9LQhwETCdwY)

For OS X 10.9 and higher, install Git for Mac by downloading and running the most recent "mavericks" installer from [this list](http://sourceforge.net/projects/git-osx-installer/files/). After installing Git, there will not be anything in your /Applications folder, as Git is a command line program. For older versions of OS X (10.5-10.8) use the most recent available installer labelled "snow-leopard" available [here](http://sourceforge.net/projects/git-osx-installer/files/). 

#Linux

The default shell is usually Bash, but if your machine is set up differently you can run it by opening a terminal and typing bash. There is no need to install anything.


There is a list of [common issues](https://github.com/swcarpentry/workshop-template/wiki/Configuration-Problems-and-Solutions) that occur during installation as a reference for instructors that may be useful on the Configuration Problems and Solutions wiki page.
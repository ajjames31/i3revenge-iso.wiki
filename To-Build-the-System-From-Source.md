Welcome to the i3revenge-iso wiki!

To Build: You must be running Arch Linux 64 bit!

Clone the i3revenge-iso repo to your system. All of the files will need to be owned by root, so I suggest creating a new directory in your home directory. You can call it whatever you like, I usually call it archiso. Then, copy all of the files from the archiso directory in the repo to the new directory on your system, like this.

sudo cp -r i3revenge-iso/archiso/* /archiso

Then, make sure that you have archiso installed to build.

sudo pacman -S archiso

You will also need to clone the "custom_repo" repo in order to build. You will need to change the pacman.conf file to show the custom_repo location on your local system. It is located at the root of the build system. The custom_repo contains the yaourt and package query packages that are needed for the iso.

Then, from a terminal, navigate to the archiso directory that you created. To begin building, run:

sudo ./build.sh -v

The process takes a while, depending on your system. When the process is finished, if there are no errors, the finished .iso will be in the archiso/out directory that was created in the build process. 

For more detailed instructions on customizing the build, see the Arch Wiki reference archiso. There are very good instructions there. 

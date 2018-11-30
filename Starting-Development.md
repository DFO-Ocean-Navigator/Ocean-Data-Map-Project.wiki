## Intro
The Ocean Navigator has a several parts that need to be setup prior to actually making changes to the code. This page should assist in setting up the required environment.

## Setup
1. Download and run the installation script found [here](https://raw.githubusercontent.com/DFO-Ocean-Navigator/Navigator-Installer/master/Installer_Linux.sh) (`bash Installer_Linux.sh`). This will take a while since we have to download several GB of data.
2. Move to a directory of your choosing (probably your `home` folder) and clone the Ocean Navigator code: `git clone https://github.com/DFO-Ocean-Navigator/Ocean-Data-Map-Project.git $install_dir/Ocean-Data-Map-Project/`.
3. The Ocean Navigator has 2 main branches: `master` and `dev`. All other branches are usually off of `dev` for any in-progress features. Minor bugfixes/changes are usually committed directly to `dev`. For the `master` branch, we have the following convention: the code on `master` and the code on our production server ("Dory") must always be the same. So, as soon as an update is merged from `dev` into `master`, the code on "Dory" must be updated immediately.
4. Move into the `Ocean-Data-Map-Project` folder. Switch branches to `dev`: `git checkout dev`.
5. We need to install the frontend packages before we can start the server. Move to the `oceannavigator/frontend` folder. Run `npm install`.
6. To have the javascript files automatically re-compile as you work on them, in the same frontend folder run `npm run dev`.
7. To start the backend web server: move up two directories `cd ../../`. Run `/opt/tools/miniconda3/bin/python runserver.py`. This will launch a single-threaded web server that will auto-reload when you make changes to the python files. Extra debug messages will also be printed here. The multi-threaded server can be started with `bash runserver.sh`.


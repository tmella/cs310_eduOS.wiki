# Helper Scripts
This page aims to detail how to get started with the labs and specifically detail what each helper script does. 
You don't want to be running code with knowledge of what it does!!

## config.sh
This file ensures that all the required dependencies are set (gcc, ld), and installs a small Github helper called hub to aid students with git automation (saving progress and forking repo etc).

The script sets the following env variables:
* WORK_DIR: absolute path to the working directory of the OS (Makefile)
* CC: sets the C compiler env variable to a the cross compiler if it was installed (else system default)
* LD: sets the linker env variable to the version included in the cross compiler package if installed (else default)
* Adds ``build-tools/bin`` to the PATH if it exists, as well as the location of the Qemu executable on DCS systems 

As part of the configuration it also downloads the following software:
* [Hub](https://github.com/github/hub): Used to automate forking and other Github only related operations, we aim to make most actions programmatic rather than relying on students interacting with the Github UI. 

It will also check for the existence of the following required executables:
* Nasm
* qemu-system-i386



> The git forking is still a work in progress this functionality is not offered by git directly, other tools need to be installed. 

## dependency-installer.sh
If you are not running this software on a Linux based system then it is likely that the compiler that you have will not be suitable for OS development. Therefore, this script was created to install all required dependencies to compile the OS (not emulate it). 

Rather than installing software (or linking) it to a root directory in your system (``usr/local``), it will download and build or extract pre-build software to directory created in the OSs working directory ``build-tools/bin``. This way it avoids being invasive on the system. 

The software installed if not present is:
* Nasm and ndisasm: x86 assembler and disassembler
* x86_64-elf tool kit: compiler, linker, objdump, etc

>Note that this script will not install the required emulator (Qemu), this has to be done manually through a package manager, as the source code takes too long to compile and build

## oshelper
The OShelper aims to automatise and remove the complexity of building and running the project, hopefully allowing students to focus solely on the OS development rather than Makefiles, environment and git issues. 

TODO add when completed
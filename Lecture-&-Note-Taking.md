#Lecture & Note Taking

Hypervisor and visualization: platform that mimics physical hardware with a variety of OS's to choose from

hypervisor: a really tiny kernel basically. 

kernel: responsible for  memory/disk space, processes, the brain and operator of the computer (CPU is the hardware brain). Kernel sits on top of the CPU. Kernel is the software brain.

operating system (OS): determines how the hardware gets used. Remember, the hw is subservient to the sw.

CMD prompts:

help dir -- displays a list of files and subdirectories in a directory

dir /A

#Biosystems

root of Windows (user data) 
C:\ -- displays everything on your hard drive
C:\users\ -- where all the user data is stored (under this is your pics, docs, movies, desktop, etc.)
ex. C:\users\Whitney (and underneath this is my documents, desktop...)

Directories are just folders. The interface for directories on our computers are literally files inside of file folders.

root of Linux (user data)
/ -- root, displays everything
/home/Whitney -- user data on Linux (underneath you'd have desktop, docs, pics...)

These folders/user folders are made available on a network

64 bit vs. 32 bit: how much memory an OS can address

32 bit-- 4GB (not very much)
64 bit-- 16 x 1024^6 (HUGE)

When perusing your Program Files vs. Program Files x86, the latter directory supports a 64 bit OS, so they can use more memory in their systems. 

Linux/BSD architecture
/lib /bin -- instead of Program Files, they are right under the root.
lib -- library
bin -- binary
Libraries: what allows the application to talk to the OS. They are called  DLLs, or Dynamic Linking Libraries. Theres a library for every language that an application is written in, and it tells the OS how to do certain things: write files, change a directory, save a page, etc. 
DLL -- translator between the app and OS

Linux: the /bin directory has a bunch of applications in it 

Windows: Program Files has apps in it.

Libraries/DLL's translate actions from the application to the operating system, like: Write a file, Open a window, CPU time (process)

\Logs -- Windows

/var/log -- Linux

Log(s): default location to where everything is logging to. When an app executes, it writes out a log so there's a record of what it's doing/what users are doing. For user-based apps, you'll see bigger system stuff in logs. 'var' is a semi-temporary zone that the system can write to. Making sure that the whole disk won't be filled up if the system/app goes crazy and starts logging everything. It's nice to have logs separated by users, too. 
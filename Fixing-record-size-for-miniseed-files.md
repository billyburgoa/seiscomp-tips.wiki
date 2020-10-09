# 512 bytes - the accepted record size in SeisComP

SeisComP works with a maximum record size of 512 bytes and when you playback an event which is registered in miniseed files and this has more than 512 bytes, then an error will arise and it won´t be possible to do this task.

# Solving the issue

So, the idea is to uniform the record size to 512 bytes or less than that (256, 128,64,32..). With this in mind is just a matter of using some basic tools.

Prior running any command let's assume there is a folder that contains the input waveform files:

`/home/usr/wf/in/`

another folder which will be for saving the resized files:

`/home/usr/wf/out/`

# MSREPACK

msrepack program will do the magic of repacking the record size in the miniseed file and it is straightforward. So, first of all, it is needed to download the software. Run the next command:

`$>wget http://github.com/iris-edu/dataselect/archive/master.zip`

once it is downloaded, then just unzip it.

`$>unzip master.zip`

This will create a folder that is called "dataselect-master" in which there is the source code for the main program called dataselect and some examples within a library called libmseed. So, first of all, let compile the libraries mseed and then the examples code in which is the msrepack program.

`$>cd dataselect-master
 $>make`

if for some reason you don't have the programs to compile then try to install build-essential and make program so that you can compile the programs. for Ubuntu the command to install the mentioned package of building programs is:

`$>sudo apt-get install build-essential`

`$>sudo apt-get install make`

So, after the dataselect is compiled, then we will have the option to access to the examples codes:


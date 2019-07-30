A program written in Python language to query the https://macaddress.io/ MAC address lookup API.

The requirements is:

* Command line(cli) only - no GUI wanted or needed. So no GUI
* Must run on linux at the command line, accepting a command line parameter and returning the data desired
* A language to choose, common in SRE's use - audience. Hence Python.
* No use of any external libraries that implement this API already.
* The challenge is to do a simple REST implementation of this protocol
* Consider security in the solution, even if it's just discussing it in the README
* Program must accept a command line parameter of a MAC address
* Program must query the API for a result over the network
* Program must output the Company Name associated with that MAC address in some useful way to the user at the command line
* Program must be dockerized (i.e. the work to make it into a docker container must be present)
* All source code for the program and Docker file must be in a github public repository
* Easy to clone the github repo to test it
* Built with "unix philosophy" and a tool for your toolbox
* A README.md file explaining it and its usage.


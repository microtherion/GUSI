# GUSI 2 
A multithreaded POSIX library

## INTRODUCTION

GUSI was an extension and partial replacement of the standard C runtime library supplied with MacOS Classic (7-9) compiler. The main objective of GUSI was to faciliate the porting of software written for UNIX systems to MacOS Classic by implementing a substantial subset of the Single Unix Specification library routines:

 - BSD style sockets.
 - Pthreads.
 - Many other POSIX facilities such as diropen().

## WHY NOW?

Needless to say, MacOS Classic is not in widespread use anymore. But as there has been some interest in retrocomputing circles, and GUSI was somewhat popular in open source software, I've tried to make the original CVS repository available with a full commit history.

I have no plans to develop GUSI any further, nor am I able to provide any tech support for it, but you're welcome to clone this repository and use it in whatever projects you may have.

Matthias Neeracher <microtherion@gmail.com> 2025-12-07 
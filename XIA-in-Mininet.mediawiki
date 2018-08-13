The various XIA experiments and tests on this wiki can be run using lightweight Mininet nodes.

XIA support was added to Mininet in Google Summer of Code 2018 by Hrishav Mukherjee.

== Installing the Mininet Code with XIA ==

=== Remove Mininet (if needed) ===

If you already have Mininet installed using a packaging system, remove Mininet using that system. For example, on Ubuntu you can do `apt-get remove mininet`.

If you already have Mininet installed from the source code, then you can do:

 sudo rm -f `which mn`
 sudo rm -f `which mnexec`
 sudo rm /usr/share/man/man1/mn.1*
 sudo rm /usr/share/man/man1/mnexec.1*

== Obtain and Install ==

 git clone https://github.com/Hrish1/mininet.git
 git checkout final
 cd mininet
 cd util/
 ./util/install.sh -fnv

== XIA Experiments in Mininet ==

TBA
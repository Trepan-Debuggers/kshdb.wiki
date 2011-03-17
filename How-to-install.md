To get the code, install git and run in a _ksh_ shell:

  git-clone git://github.com/rocky/kshdb.git
  cd kshdb
  ./autogen.sh  # Add configure options. See ./configure --help 

If you've got a suitable ksh93t installed, then
  make && make test

To try on a real program such as perhaps /etc/profile:
  ./kshdb /etc/profile # substitute /etc/profile with your favorite ksh script

If you are happy and "make test" above worked, install via:
  sudo make install

and uninstall with 
  sudo make uninstall # ;-)

See INSTALL in the repositiory for generic configure installation instructions.


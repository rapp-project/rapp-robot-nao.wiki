Probably you will need to install <a href="ftp://ftp.gnu.org/gnu/automake/automake-1.9.6.tar.gz">automake</a>.

## Install Bigloo
Bigloo is an implementation of the Scheme programming language.

Follow the instructions:
   * Get the latest version of Bigloo, e.g. from <a href="ftp://ftp-sop.inria.fr/indes/rapp/hop/2015-05-07/bigloo4.2a.tar.gz">here</a>
   * Install Bigloo:

```
./configure
make
sudo make install
make clean
```

## Install HOP server

The HOP framework is used for downloading RApps, communication between dynamic agent and cloud agent and invoking services provided by the repository agent. HOP requires installation of Bigloo.

Follow the instructions:
   * Get latest version of HOP, e.g. from <a href="ftp://ftp-sop.inria.fr/indes/rapp/hop/2015-05-07/hop-3.0.0-pre14.tar.gz">here</a>
   * Install HOP:

```
./configure
make
sudo make install
make clean 
```
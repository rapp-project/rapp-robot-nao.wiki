Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Next: [Running and configuration of repository agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-and-configuration-of-repository-agent)

# Preparation of repository agent
Probably you will need to install <a href="ftp://ftp.gnu.org/gnu/automake/automake-1.9.6.tar.gz">automake</a>.

## Install Bigloo
Bigloo is an implementation of the Scheme programming language.

Follow the instructions:
   * Get latest version of Bigloo, <a href="ftp://ftp-sop.inria.fr/indes/fp/Bigloo/bigloo4.2a-alpha22Apr15.tar.gz">download bigloo4.2a-alpha22Apr15.tar.gz</a>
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
   * Get latest version of HOP, <a href="ftp://ftp-sop.inria.fr/indes/fp/Hop/hop-3.0.0-pre14.tar.gz">download hop-3.0.0-pre14.tar.gz</a>
   * Install HOP:

```
./configure
make
sudo make install
make clean 
```
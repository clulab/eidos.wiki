# How to run Eidos on the Arizona HPC cluster

This document contains a sequence of step-by-step instructions describing how to run Eidos batch jobs on the UA HPC cluster (`ocelote`). Obviously, this is valid only for UA people. 

For all these instructions the following variables are used:
- `NETID`: your UA NetID, e.g., `msurdeanu` for Mihai
- `SCALAVER`: scala version used by Eidos, e.g., `2.12.4`
- `EIDOSVER`: Eidos version used, e.g., `0.2.2-SNAPSHOT`
- `HDIR`: your home directory on ocelote, e.g., `/home/u13/msurdeanu` for Mihai

## Create an account

In case you do not have an HPC account, create one using the instructions listed here: https://docs.hpc.arizona.edu/display/UAHPC/Account+Creation

If you have one, skip to the next step.

## Login to ocelote

```
ssh NETID@hpc.arizona.edu
ocelote
```

## Install scala in your home directory on ocelote

Download scala from here: https://www.scala-lang.org/download/all.html

Copy the tar file to your home directory on ocelote:
```
scp scala-SCALAVER.tar NETID@filexfer.hpc.arizona.edu:
```

Login to ocelote (see above) and then:
```
tar xvf scala-SCALAVER.tar
```

Open your `.bash_profile` and add the `bin/` directory to your path:
```
vi .bash_profile
```
then add the following line before `export $PATH`:
```
PATH=$PATH:HDIR/scala-SCALAVER/bin
```

Make sure it works:
```
source ~/.bash_profile
scala -version
```

## Build and transfer the Eidos fat jar to ocelote

On your work machine, in the `eidos` directory:
```
sbt assembly
scp target/scala-2.12/eidos-assembly-EIDOSVER.jar NETID@filexfer.hpc.arizona.edu:.
```





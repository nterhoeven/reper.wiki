# Installation
There are three ways of installing reper on your system: Docker, Singularity and a manual installation.
The preferred ways are Docker and Singularity since all dependencies are automatically dealt with.

## Docker
In order to run reper, you need a config file. An example is included in the github repository.
```
git clone https://github.com/nterhoeven/reper.git
```
Then you can either build a Docker container yourself
cd reper
```
docker build .
```
or download the existing container from Dockerhub
```
docker pull nterhoeven/reper
```

 
## Singularity
In order to run reper, you need a config file. An example is included in the github repository.
```
git clone https://github.com/nterhoeven/reper.git
```
You can now build the Singularity container with
```
cd reper
sudo singularity build reper-singularity.img Singularity
```


## manual installation
First you should make sure to have all [dependencies](https://github.com/nterhoeven/reper/wiki/System-requirements#dependencies) installed. Then you can clone the github repository
```
git clone https://github.com/nterhoeven/reper.git
```
As second step, you have to tell reper where the dependencies can be found. Therefore
you have to edit the second section of the `reper.conf` file.
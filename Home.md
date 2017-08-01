Welcome to the Dockerfiles wiki!
** Scattered notes on working with Docker images and containers
*** List of some basic commands[fn:1]
	#+BEGIN_EXAMPLE
	docker build -t friendlyname .  # Create image using this directory's Dockerfile
	docker run -p 4000:80 friendlyname  # Run "friendlyname" mapping port 4000 to 80
	docker run -d -p 4000:80 friendlyname         # Same thing, but in detached mode
	docker ps                                 # See a list of all running containers
	docker stop <hash>                     # Gracefully stop the specified container
	docker ps -a           # See a list of all containers, even the ones not running
	docker kill <hash>                   # Force shutdown of the specified container
	docker rm <hash>              # Remove the specified container from this machine
	docker rm $(docker ps -a -q)           # Remove all containers from this machine
	docker images -a                               # Show all images on this machine
	docker rmi <imagename>            # Remove the specified image from this machine
	docker rmi $(docker images -q)             # Remove all images from this machine
	docker login             # Log in this CLI session using your Docker credentials
	docker tag <image> username/repository:tag  # Tag <image> for upload to registry
	docker push username/repository:tag            # Upload tagged image to registry
	docker run username/repository:tag                   # Run image from a registry
	#+END_EXAMPLE
*** Building a docker image
	There are multiple ways of making a new docker image (detailed steps for each approach are below): 
	1. Start by running a docker container (with =docker run=) based on an existing image with bash,
	   install software and make necessary changes, and then exit from the docker and 
	   commit the docker as a new image.
	2. Build a docker from a Dockerfile. In this method the commands for installing 
	   software and making changes are put in a Dockerfile. And the docker image is 
	   built via the =docker build= command (see Getting started from Docker Documentation:
	   https://docs.docker.com/get-started/part2/#dockerfile).
	I prefer the first method for debugging and testing, 
	but this method is not easy to replicate because the steps for making a docker image 
	are not easily retrievable. So, I usually start by the first method and open 
	up a Dockerfile and add the steps to the Dockerfile as I install software /modify my container
	from bash. Finally, I test the Dockerfile by building an image from it to make sure it works.
**** Starting a docker from a container
	 I often like to test a Dockerfile by trying the installation commands one by one inside an image.
	 Here are some example commands/steps:
	 - First change to the directory that contains the necessary files (e.g. software binary 
	   files). Mounting the directory to docker (by flag =-v=) saves some time in testing.
	 - To start a docker container based on ubuntu:14.04
	   #+BEGIN_EXAMPLE
	   docker run -it -v `pwd`:`pwd` -w `pwd` ubuntu:14.04 /bin/bash
	   #+END_EXAMPLE
	 - To make an image from a container:
	   #+BEGIN_EXAMPLE
	   docker commit ec65269ee843 ubuntu1404-with-salome-8p2
	   #+END_EXAMPLE

**** Building the docker from a Dockerfile
	- Building the docker using a Dockerfile requires downloading the necessary 
	  files for installation (if any) and the Dockerfile in a directory.
	- Build the docker image by running this command (from inside the folder that contains the Dockerfile):
	  #+BEGIN_EXAMPLE
	  docker build -t salome-ubuntu14 . 	  
	  #+END_EXAMPLE

*** Adding user to docker container/image
	See example in salome Dockerfile 
	Also see this:
	https://stackoverflow.com/questions/27701930/add-user-to-docker-container
*** Good tutorials
	- Getting started from Docker Documentation:
	  [[https://docs.docker.com/get-started/]]
	- Docker RUN vs CMD vs ENTRYPOINT
	  http://goinbigdata.com/docker-run-vs-cmd-vs-entrypoint/
*** Some examples for running applications headless (using xvfb)
	- docker-selenium-xvfb:
	  https://github.com/sminnee/docker-selenium-xvfb
	- docker-chrome-xvfb:
	  https://github.com/kfatehi/docker-chrome-xvfb
	  Also see README in Docker Hub:
	  https://github.com/kfatehi/docker-chrome-xvfb
	  and this article:
	  https://www.theguild.nl/headless-cucumbers-and-capybaras-with-selenium-and-hudson/
	  
*** Pulling  and running the image from the remote repository:
	You can use docker run and run your app on any machine with this command:
	#+BEGIN_EXAMPLE
	docker run  username/repository:tag	
	#+END_EXAMPLE
	*If the image isn’t available locally on the machine, Docker will pull it from the repository.*
*** Running docker from the current directory 
	#+BEGIN_EXAMPLE
	docker run -i -t -v `pwd`:`pwd` -w `pwd` -u $(id -u):$(id -g)  paraview5_4  /bin/bash   	
	#+END_EXAMPLE
	Adding =-u $(id -u):$(id -g)= results in the right user and group for the generated files.
*** Running paraview inside docker
	#+BEGIN_EXAMPLE
	Xvfb :1 -screen 0 1024x768x16 2>/dev/null &  
	DISPLAY=:1 pvpython --mesa-llvm    saveSphere.py 
	#+END_EXAMPLE
*** Installing xvfb to run pvpython inside docker
	#+BEGIN_EXAMPLE
	apt-get update
	apt-get install -y xorg xvfb  dbus-x11 xfonts-100dpi xfonts-75dpi xfonts-cyrillic
	#+END_EXAMPLE
*** Docker creates files as root in mounted volume
	See these solutions: 

	https://stackoverflow.com/questions/30052019/docker-creates-files-as-root-in-mounted-volume

	https://stackoverflow.com/questions/27925006/using-host-environment-variables-with-dockerfile

	and 

	https://github.com/moby/moby/issues/3206

	These two files are mentioned as part of the solution in the previous link:

	https://github.com/BD2KGenomics/cgl-docker-lib/blob/master/mutect/runtime/Dockerfile#L16

	https://github.com/BD2KGenomics/cgl-docker-lib/blob/master/mutect/runtime/wrapper.sh#L5

	*This seems to be working fine:*
	#+BEGIN_EXAMPLE
	docker_run="docker run --rm  -i   -v `pwd`:`pwd` -w `pwd`  -u $(id -u):$(id -g) marmarm/paraview:v5_4   /bin/bash" 
	#+END_EXAMPLE
	Adding =-u $(id -u):$(id -g)= results in the right user and group for the generated files.
	*But sometimes this methods generates an error if a user is not added to the docker image already.* To
	solve this problem add the following lines to the Docker file to add a user to the docker image. 
	The name of the user doesn't really matter. 
	#+BEGIN_EXAMPLE
	RUN useradd -ms /bin/bash  newuser
	USER newuser
	#+END_EXAMPLE
*** How do I move repositories among organization in Docker Hub?
	https://success.docker.com/Cloud/Solve/How_do_I_move_repositories_among_organization_in_Docker_Hub%3F
*** Copy directory to other directory at Docker using ADD command[fn:2]
	#+BEGIN_EXAMPLE
	ADD go /usr/local/	
	#+END_EXAMPLE
	will copy the contents of your local go directory in the /usr/local/ directory of your docker image.
	
	To copy the go directory itself in /usr/local/ use:
	#+BEGIN_EXAMPLE
	ADD go /usr/local/go	
	#+END_EXAMPLE
	or
	#+BEGIN_EXAMPLE
	COPY go /usr/local/go	
	#+END_EXAMPLE
*** Create an image from a container
	- First list the dockers:
	  #+BEGIN_EXAMPLE
	  docker ps -a
	  #+END_EXAMPLE
	  #+BEGIN_EXAMPLE
	   docker ps -a
	   CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                          PORTS               NAMES
	   c82891fffea4        ubuntu:16.04        "/bin/bash"         43 minutes ago      Exited (0) About a minute ago                       kind_yonath
	   2ee33d4a1ca8        ubuntu:16.04        "/bin/bash"         55 minutes ago      Exited (100) 43 minutes ago                         frosty_hypatia
	   72191b13e285        ubuntu:16.04        "/bin/bash"         About an hour ago   Exited (0) 58 minutes ago                           eager_lamarr
	   d8e616176ecf        ubuntu:14.04        "/bin/bash"         3 hours ago         Exited (0) 2 hours ago 
	  #+END_EXAMPLE
	  Then, use =commit= to add an image from a container. For example
	  #+BEGIN_EXAMPLE
	  docker commit c82891fffea4 openfoam4notteste
	  #+END_EXAMPLE
*** Removing old and unused Docker images and  containers 
	#+BEGIN_EXAMPLE
	docker container prune
	docker image prune
	#+END_EXAMPLE
*** Creating small dockers:
	See this page:
	https://www.ianlewis.org/en/creating-smaller-docker-images
	and 
	https://www.dajobe.org/blog/2015/04/18/making-debian-docker-images-smaller/
	Some points:
	- Use *one* =RUN= to prepare, configure, make, install and cleanup.
	  This avoids making several docker layers.
	- Cleanup with: =apt-get remove --purge -y $BUILD_PACKAGES $(apt-mark showauto) && rm -rf /var/lib/apt/lists/*=

*** Using the RUN instruction in a Dockerfile with 'source' does not work
	Replace =source= with =.=

** Footnotes 
[fn:1] https://docs.docker.com/get-started/part2/#recap-and-cheat-sheet-optional

[fn:2] https://stackoverflow.com/questions/26504846/copy-directory-to-other-directory-at-docker-using-add-command

The purpose of this document is to show the step by step process of
creating a docker container and running your applications in it.

Blender
=======

In this example we will run the bash script “genAnimationElbow3D.sh”
inside a docker container. The documentation associated with this script
along with the files and directories required by it can be downloaded
from <https://github.com/parallelworks/blender>. If blender is properly
installed on your local machine you should be able to run
genAnimationElbow3D.sh on the terminal of your local machine by typing
“./genAnimationElbow3D.sh” in the command line. In addition to blender,
the code also runs some basic Linux commands, which can be found in any
Ubuntu distribution, and the “convert” command, which is not as common.

| genAnimationElbow3D.sh                                                                                   |
|----------------------------------------------------------------------------------------------------------|
| \#!/bin/bash                                                                                             
                                                                                                           
 \# Number of scenes to be rendered                                                                        
                                                                                                           
 Nscenes=4                                                                                                 
                                                                                                           
 \# Name of the stout file for debugging                                                                   
                                                                                                           
 logFileName='blenderLog.txt'                                                                              
                                                                                                           
 \# Choose case: damBreak or elbow                                                                         
                                                                                                           
 rm 'sceneOptions.txt'                                                                                     
                                                                                                           
 options='paramSceneOptions\_elbow3D.txt'                                                                  
                                                                                                           
 echo 'Starting Animation ...' &gt;$logFileName                                                            
                                                                                                           
 for scene in \`seq 0 $Nscenes\`                                                                           
                                                                                                           
 do                                                                                                        
                                                                                                           
 sceneName=\`printf %04d%s ${scene%}\`                                                                     
                                                                                                           
 path2blended="blendedFiles/elbow3D/$sceneName"                                                            
                                                                                                           
 echo "Scene: $scene/$Nscenes"                                                                             
                                                                                                           
 \# Changing path/name of the input/output files                                                           
                                                                                                           
 sed "s/@num@/$scene/g" $options &gt; sceneOptions.txt                                                     
                                                                                                           
 echo "Scene: $scene"&gt;&gt;$logFileName                                                                  
                                                                                                           
 echo 'Starting ...'&gt;&gt;$logFileName                                                                   
                                                                                                           
 blender -b --python renderScene.py 'sceneOptions.txt' $path2blended&gt;&gt;$logFileName                   
                                                                                                           
 echo 'Completed ...'&gt;&gt;$logFileName                                                                  
                                                                                                           
 echo '----------------------'&gt;&gt;$logFileName                                                         
                                                                                                           
 done                                                                                                      
                                                                                                           
 \# Generating .gif animation                                                                              
                                                                                                           
 convert $(for a in blendedFiles/elbow3D/\*\*.png; do printf -- "-delay 10 %s " $a; done; ) animation.gif  |

Therefore, we will start a docker container from an Ubuntu 14.04 version
by running the command “docker run -it -v \`pwd\`:/scratch -w /scratch
ubuntu:14.04”, where:

-   “-it” will open the container in interactive mode. This means you
    will have access to a terminal inside the container and will be able
    to make changes to it once at a time.

-   “-v \`pwd\`:/scratch ” will mount the current directory in your
    local machine into a new directory under the path “/scratch” in the
    docker container. This means that both your local machine and the
    container have access to this directory and that any changes made to
    it or its child directories within either of them will also show up
    in the other. However, the “/scratch” directory will disappear from
    the container after exiting from it (by using command “exit”).

-   “-w /scratch ” will set the working directory inside the container
    to the mounted directory.

-   “ubuntu:14:04” will open a container with basic Ubuntu:14:04
    installed in it.

Doing this will change the path in your terminal from your local machine
to the docker container such that the path should start with a string
that is similar to “root@c5e4635b6ed9:”, where the number following the
@ symbol is the new container’s id number. The container will be empty
except for the Ubuntu:14.04 basic directories, the mounted current
directory and its child directories, as you may check by exploring
around and typing “ls”. Note that the mounted directory and its child
directories are being shared by the docker container and your local
machine. Therefore, any changes made to them will show up in both
places. However, you currently won’t be able to execute the command
“./genAnimationElbow3D.sh” inside the container. Trying so will trigger
the error messages shown below. Furthermore, you can use the command
“which blender” and “which convert”, which provides the path to an
installed application, and check that they are not currently installed
in the docker container.

| root@c5e4635b6ed9:/scratch\# ./genAnimationElbow3D.sh         
                                                                
 ./genAnimationElbow3D.sh: line 21: blender: command not found  
                                                                
 ./genAnimationElbow3D.sh: line 26: convert: command not found  |
|---------------------------------------------------------------|

**1. Prepare container**

Therefore, the first step is to install these applications in the
container as you would do, and probably have done, in your local machine
by typing the commands “apt-get update”, “apt-get install blender -y”
and “apt-get install ImageMagick -y” (this last one will install the
convert command). Now, you should be able to run the
“./genAnimationElbow3D.sh” command inside the container. Note that its
output will show up in the corresponding shared child directory
“/blendedFiles/elbow3D” in both the container and your local machine.

**2. Make an image of the container**

Now that the container is ready, we will make an image of it. Open a new
terminal in your local machine, without closing the docker terminal, and
type the command “docker ps”, which displays info about the ongoing
docker processes in this machine. The recently created process should
appear along with its CONTAINER ID number, as shown below.

| CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES 
                                                        
 c5e4635b6ed9 ubuntu:14.04 "/bin/bash" 31 minutes ago   |
|-------------------------------------------------------|

Then, type “docker commit containerID imageName”, where containerID
should be replaced by the actual number and imageName by the desired
name for this image. In the tutorial, “containerID” is replaced by
“c5e4635b6ed9” and the chosen “imageName” is “ubuntu-with-blender”.

**3. Tag the image:**

The next step will be to tag this image. Before tagging the image you
will need access to a docker account in <https://hub.docker.com/>. Once
you have access to this account, you will type the command “docker tag
imageName userName/repositoryName:tagName”, where imageName, userName,
repositoryName and tagName should be respectively replaced by
“ubuntu-with-blender”, your user name in <https://hub.docker.com/> and
the chosen repository and tag names. For example, I used “docker tag
ubuntu-with-blender avidalto/blender:tutorial”.

**4. Publish the image:**

After doing this step, you are ready to publish the image on your
<https://hub.docker.com/> account by typing the command “docker push
userName/repositoryName:tagName”. For example, I used “docker push
avidalto/blender:tutorial”. Once your image is uploaded, you will be
able to access it from your docker hub account.

**5. Pull and run the image from the remote repository:**

At this point, you should be able to download the entire repository with
the “genAnimationElbow3D.sh” script from
<https://github.com/parallelworks/blender>, “cd” inside it and run this
script inside your docker container from any machine without having to
install anything. In this tutorial we will cover two ways of doing this.

First, you may open the container, in a similar way as you already did
when you were preparing it, by running the command” “docker run -it -v
\`pwd\`:/scratch -w /scratch userName/repositoryName:tagName”, for
example, “docker run -it -v \`pwd\`:/scratch -w /scratch
avidalto/blender:tutorial”. Doing this will again map your current
directory to a new directory named “/scratch” inside the container (“-v
\`pwd\`:/scratch”) and open a terminal in directory “/scratch” (“-w
/scratch”). Therefore, you can now run the command
“./genAnimationElbow3D.sh” and then exit the container by typing “exit”.
Remember that any changes made to the shared directory or its child
directories will remain in your local machine after exiting the
container. However, the “/scratch” directory will disappear from the
container after exiting from it.

Another option is to run the following command “docker run --rm -i -v
\`pwd\`:/scratch -w /scratch -u$(id -u):$(id -g)
avidalto/blender:tutorial /bin/bash genAnimationElbow3D.sh
1&gt;&gt;sout.txt 2&gt;&gt;serr.txt”, again replacing
“avidalto/blender:tutorial” by your “userName/repositoryName:tagName”.
This command will run “/bin/bash genAnimationElbow3D.sh” in the
“/scratch” directory within the container and without opening a terminal
inside it. Also, the standard output and error will be dumped into files
“sout.txt” and “serr.txt”, respectively. Finally, option “-u$(id
-u):$(id -g)” will map your local user into the container preventing you
from running commands with root privileges.

CalculiX and Unical
===================

The following explanation assumes that the reader is familiar with the
steps presented in the Blender docker example. In this example we will
dockerize CalculiX and Unical in the beadOnPlate workflow
<https://github.com/parallelworks/welding>. CalculiX is FEA tool and
Unical is a mesh converter from Salome to CalculiX. In this case we will
follow a different approach to the one presented in the blender example.
Instead of installing CalculiX from scratch, we will move the built
CalculiX code from the local machine into the container. This example
also shows how to modify the scripts to run the necessary commands
inside the docker container. The parts of the scripts that we need to
modify are shown below. Note that we have defined the environmental
variable embeddedDocker. If embeddedDocker is true (green) the commands
are run inside the container, otherwise (blue), the commands are run
locally.

The script “compileCcx3.sh” requires the file “ccx-212-patch.tgz” that
contains the built CalculiX code. In the local machine this file is
located in the “/lib” directory and is copied from there into the
“utils” directory of the workflow, where it is unzipped. Similarly, in
the dockerized version the file is being copied from the “/lib”
directory in the container. Therefore, in this example you will see how
to move file “ccx-212-patch.tgz” into such location within the
container. Then, CalculiX is compiled in this script using the command
“make”. The “runUnical.sh” script first converts the mesh from Salome to
CalculiX format and then runs the preprocessing tool cgx by executing
the binary files “unical” and “cgx\_2.12”, respectively. In the local
machine the path to these files is added to the PATH environmental
variable. On the other hand, we will copy these files to the “/bin”
directory of the docker container, thus, their location will be included
by default in the PATH variable. Finally, the compiled CalculiX is run
in script “runSim.sh”. Note that in addition to copying these file into
the container we will need to install the various libraries required for
compiling and running CalculiX into the basic version of Ubuntu:14.04
that comes with the container.

| **compileCcx3.sh**                                                                                                                      | **runUnicalCgx.sh**                                                                                                                                 |
|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| if \[ "$**embeddedDocker**" = true \] ; then                                                                                            
                                                                                                                                          
 **docker run --rm -i -v \`pwd\`:\`pwd\` -w \`pwd\` -u 0:0 avidalto/calculix:v12 cp /lib/ccx-212-patch.tgz utils/ccx-212-patch.tgz**      
                                                                                                                                          
 else                                                                                                                                     
                                                                                                                                          
 **cp /lib/ccx-212-patch.tgz utils/ccx-212-patch.tgz**                                                                                    
                                                                                                                                          
 fi                                                                                                                                       
                                                                                                                                          
 tar -zxf utils/ccx-212-patch.tgz -C $extractDir                                                                                          
                                                                                                                                          
 cp $BCFortranFile $extractDir/ccx-212-patch/src/                                                                                         
                                                                                                                                          
 if \[ "$**embeddedDocker**" = true \] ; then                                                                                             
                                                                                                                                          
 cd $extractDir/ccx-212-patch/                                                                                                            
                                                                                                                                          
 **docker run --rm -i -v \`pwd\`:/scratch -w /scratch/src -u 0:0 avidalto/calculix:v12 make**                                             
                                                                                                                                          
 else                                                                                                                                     
                                                                                                                                          
 **cd $extractDir/ccx-212-patch/src/**                                                                                                    
                                                                                                                                          
 **make**                                                                                                                                 
                                                                                                                                          
 fi                                                                                                                                       | \# Convert the mesh.unv file to mesh\_OUT.inp file                                                                                                  
                                                                                                                                                                                                                                                                                                
                                                                                                                                           AbqMeshFile=$meshDir/mesh\_OUT.inp \# !!! Make sure the name matches the name of the file read in prefbdFile                                         
                                                                                                                                                                                                                                                                                                
                                                                                                                                           printf '\\nUnical output \\n------------\\n' &gt;&gt; $fOut                                                                                          
                                                                                                                                                                                                                                                                                                
                                                                                                                                           printf '\\nUnical errors \\n------------\\n' &gt;&gt; $fErr                                                                                          
                                                                                                                                                                                                                                                                                                
                                                                                                                                           if \[ "$**embeddedDocker**" = true \] ; then                                                                                                         
                                                                                                                                                                                                                                                                                                
                                                                                                                                           **docker run --rm -i -v \`pwd\`:/scratch -w /scratch -u 0:0 avidalto/calculix:v11 unical $unvMeshFile $AbqMeshFile**                                 
                                                                                                                                                                                                                                                                                                
                                                                                                                                           else                                                                                                                                                 
                                                                                                                                                                                                                                                                                                
                                                                                                                                           **export PATH=$PATH:$UNICALPATH:$CGXPATH**                                                                                                           
                                                                                                                                                                                                                                                                                                
                                                                                                                                           **unical $unvMeshFile $AbqMeshFile 1&gt;&gt;$fOut 2&gt;&gt;$fErr**                                                                                   
                                                                                                                                                                                                                                                                                                
                                                                                                                                           fi                                                                                                                                                   
                                                                                                                                                                                                                                                                                                
                                                                                                                                           \# Generate the files required by ccx from mesh\_OUT.inp                                                                                             
                                                                                                                                                                                                                                                                                                
                                                                                                                                           printf '\\ncgx output \\n------------\\n' &gt;&gt; $fOut                                                                                             
                                                                                                                                                                                                                                                                                                
                                                                                                                                           printf '\\ncgx errors \\n------------\\n' &gt;&gt; $fErr                                                                                             
                                                                                                                                                                                                                                                                                                
                                                                                                                                           cp $prefbdFile $meshDir/                                                                                                                             
                                                                                                                                                                                                                                                                                                
                                                                                                                                           cd $meshDir/                                                                                                                                         
                                                                                                                                                                                                                                                                                                
                                                                                                                                           prefbdFileName=$(basename $prefbdFile)                                                                                                               
                                                                                                                                                                                                                                                                                                
                                                                                                                                           allinoneFileName=$(basename $allinoneFile)                                                                                                           
                                                                                                                                                                                                                                                                                                
                                                                                                                                           if \[ "$**embeddedDocker**" = true \] ; then                                                                                                         
                                                                                                                                                                                                                                                                                                
                                                                                                                                           **docker run --rm -i -v \`pwd\`:/scratch -w /scratch -u 0:0 avidalto/calculix:v11 cgx\_2.12 -bg $prefbdFileName 1&gt;&gt;cgx.out 2&gt;&gt;cgx.err**  
                                                                                                                                                                                                                                                                                                
                                                                                                                                           else                                                                                                                                                 
                                                                                                                                                                                                                                                                                                
                                                                                                                                           **cgx\_2.12 -bg $prefbdFileName 1&gt;&gt;cgx.out 2&gt;&gt;cgx.err**                                                                                  
                                                                                                                                                                                                                                                                                                
                                                                                                                                           fi                                                                                                                                                   |
| **runSim.sh**                                                                                                                           |                                                                                                                                                     |
| \# Run simulation with EXODUSII output for ParaView                                                                                     
                                                                                                                                          
 if \[ "$**embeddedDocker**" = true \] ; then                                                                                             
                                                                                                                                          
 **cp $WORK\_DIR/$CcxExec $execDir**                                                                                                      
                                                                                                                                          
 **ccxBinName=$(basename "$CcxExec")**                                                                                                    
                                                                                                                                          
 **cd $execDir**                                                                                                                          
                                                                                                                                          
 **docker run --rm -i -v \`pwd\`:/scratch -w /scratch -u $(id -u):$(id -g) avidalto/calculix:v11 ./$ccxBinName $ccxfileRootName -o exo**  
                                                                                                                                          
 **cd $WORK\_DIR **                                                                                                                       
                                                                                                                                          
 else                                                                                                                                     
                                                                                                                                          
 **cd $execDir**                                                                                                                          
                                                                                                                                          
 **$WORK\_DIR/$CcxExec $ccxfileRootName -o exo**                                                                                          
                                                                                                                                          
 **cd $WORK\_DIR**                                                                                                                        
                                                                                                                                          
 fi                                                                                                                                       |                                                                                                                                                     |

**1. Prepare container**

In this example we will show how to create the container all at once,
however, you can create it step by step as long as you commit and push
all the changes before exiting the container. First, copy the required
files (ccx-212-patch.tgz, unical and cgx\_2.12) into a common directory
and move into it. Then, start a container with Ubuntu:14.04 by typing
the command “docker run -it -v \`pwd\`:/scratch -w /scratch
ubuntu:14.04”. Now, copy the “unical” and “cgx\_2.12” file into the
“/bin” directory of the container with the command “cp unical cgx\_2.12
/bin”. This way, the files will be present by default in the $PATH
within the container. Similarly, copy “ccx-212-patch.tgz” into the
“/lib” directory by typing “cp ccx-212-patch.tgz /bin”. Remember to
commit and push this image before exiting the container in order to save
the files in it!

Before being able to execute the binary files or run the command make
you will need to install various required libraries. In order to do so,
run the following commands:

-   apt-get update

-   apt-get install gfortran -y

-   apt-get install make -y

-   apt-get install gcc-4.4 -y

-   apt-get install libcnf-dev -y

-   apt-get install f2c -y

-   apt-get install liblapack3gf -y

-   apt-get install liblapack-dev -y

-   apt-get install libexodusii-dev -y

-   apt-get install libgl1-mesa-dev libglu1-mesa-dev libxi-dev
    libxmu-dev -y

Once the libraries are installed, steps 2, 3 and 4 are the same as in
the blender docker example. The commands used for these steps in the
tutorial are summarized below. Remember to replace the actual container
ID number, docker hub user account, image name, repository name and tag
name.

-   docker commit de21f165d3a5 ubuntu-with-calculix

-   docker tag ubuntu-with-calculix avidalto/calculix:tutorial

-   docker push avidalto/calculix:tutorial

**5. Pull and run the image from the remote repository:**

The last step will be to modify scripts as shown in green above. Unlike
the blender docker example, we won’t be using bash scripts to run the
commands (cp, make, unical …), thus, we don’t need to use the command
“/bin/bash” after “avidalto/calculix:tutorial”. Instead, we will be
running commands in two different ways. The commands “cp”, “make”,
“unical” and “cgx-2.12” are being run by typing their names directly,
since their executable binary files are located in the “/bin” or
“/usr/bin” directories of the container, which are by default included
in the PATH. However, CalculiX needs to be compiled for each case so the
resulting binary file is run from its directory. In this case its
directory is also the current directory (cd $exeDict) so we provide the
path to the executable file by typing “./$ccxBinName”. Note that the
name of the command is stored in variable “$ccxBinName” and preceded by
“./”, which is required to execute files located in the current
directory and not in the PATH.

Finally, note that in the compileCcx3.sh script we are mapping the
entire directory “$extractDir/ccx-212-patch/” in our local machine into
the “/scratch” directory in the container, as specified in option “-v
\`pwd\`:/scratch”. However, we choose its child directory
“$extractDir/ccx-212-patch/src” as our working directory, as specified
in option “-w /scratch/src”. The reason for doing this is that the
“make” command must run from inside the “/src” directory but requires
its parent directory “$extractDir/ccx-212-patch” to do so.

**6. Swift configuration:**

In order to run these scripts as part of a swift workflow you might need
to make some changes the “.conf” file. You need to make sure that swift
is running the jobs in a directory that contains the actual files,
instead of links to these files. Otherwise, only the links will be
mapped into the container were these will not be pointing to the
required input files. Therefore, you will have to add the following line
to the “.conf” file: scratch: "/home/avidalto/welding/jobs". The scratch
option will guarantee that the input files are copied to the specified
absolute path and run the jobs in this directory. Finally, you can also
use the “.conf” file to define the environmental variables, as shown in
the lines below. In this example, these variables are: embeddedDocker,
UNICALPATH and CGXPATH.

| scratch: "/home/ubuntu/alvaro/welding/jobs" 
                                              
 app.ALL {                                    
                                              
 env.UNICALPATH: "/core/unical-bin/"          
                                              
 env.CGXPATH: "/core/cgx-212\_bin/"           
                                              
 executable: "\*"                             
                                              
 env.embeddedDocker:"true"                    |
|---------------------------------------------|


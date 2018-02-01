### Requirements:

Before you can run your personal local version of DVID you must make sure you have installed Docker:
* Windows: https://www.docker.com/docker-windows 
* MAC: https://www.docker.com/docker-mac

### Local empty DVID server using docker:

DVID allows you to spin up your own DVID local server from within a docker container. From your terminal, you can do the following:

```
% docker pull flyem/dvid
% docker run --volumes-from <OPT:VOLUME> -p <PORT>:8000 -it flyem/dvid
```

These commands will create an empty DVID database.

On linux, DVID can be accessed at 127.0.0.1:< PORT >. For Mac and Windows, DVID is available at the virtual machine address with the specified port. For convenience, the dvid-console is installed with dvid.

### Running a local DVID server with public data from docker:

If you want to spin up a server with some public data you can execute the following:

```
% docker pull flyem/dvid-fib25db
% docker run --name fib25db -d flyem/dvid-fib25db
% docker run --volumes-from fib25db -p 8000:8000 -it flyem/dvid
```

This will create a server in https://localhost:8000 

### Running a local DVID server with public data with visible host file:

If you wish to load data from a host file onto the dvid repositories you create then you must run your docker container with a mounted host file like so:

```
%docker pull flyem/dvid-fib25db
%docker run -v /Path/to/data/images/:destination/data/file --name fib25db -d flyem/dvid-fib25db
% docker run --volumes-from fib25db -p 8000:8000 -it flyem/dvid
```

This will also create an accessible and visible DVID server in https://localhost:8000

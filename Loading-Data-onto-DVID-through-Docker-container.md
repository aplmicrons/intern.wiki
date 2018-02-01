Once the docker container is running and mounted with the desired data file, then you can upload data to which ever data repository you create.

### Creating a new repository:

One DVID server can manage different repositories (repos), each of which correspond to a set of possibly versioned data in a consistent coordinate system. We think of a repo as all the data associated with a particular alignment of images. If the underlying image data is changed dramatically, e.g., through realignment, warping, etc, it should be given a separate repo. We create a new repo like so:

Using docker you can create a new repo:

```
% docker exec CONTAINER_NAME new DATASET_NAME "Dataset note"
```
An example of its use would be:
```
% docker exec pensive_lama new DummyData "Testing data files"
```

### Creating a new data space for a repository:

Now you can create a an instance of a supported data type for the new repo:

```
% docker exec CONTAINER_NAME dvid repo UUID new uint8blk INSTANCE_NAME
```
An example of its use would be:
```
% docker exec pensive_lama dvid repo c75 new uint8blk MyData
```

### Loading your data:

When running your docker container you mounted a host file to the docker container you created. This allows you to access the data in your host file from the container using the destination path you created when you first ran the docker container. 

To load data you can use docker and dvid through the command line:

```
$ docker exec CONTAINER_NAME dvid node UUID INSTANCE_NAME load OFFSET "path/to/sample/*.png"
```
An example of this command:
```
$ docker exec pensive_lama dvid node c75 MyData load 0,0,100 "path/to/sample/*.png"
```

Note the offset shows the initial (x,y,z) coordinate in the created space to which you will be loading your data. 
The dvid load command currently supports .png .tif and .jpeg type data. 

You can view all your loaded data on your local port and visualize the data using DVID's imagetile tool.

### Deleting a data instance

You've grown tired of this data and want to delete it from your DVID server.  You can do this via the following command:

    % dvid repo c7 delete grayscale

Deletions are asynchronous so while it the command returns immediately and you will no longer be able to see the data instance on the web console, the actual deletion of key-value pairs may take some time depending on the size of the data instance.
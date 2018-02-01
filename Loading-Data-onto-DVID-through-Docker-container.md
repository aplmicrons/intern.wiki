Once the docker container is running and mounted with the desired data file, then you can upload data to which ever data repository you create.

### Creating a new repository:

One DVID server can manage different repositories (repos), each of which correspond to a set of possibly versioned data in a consistent coordinate system. We think of a repo as all the data associated with a particular alignment of images. If the underlying image data is changed dramatically, e.g., through realignment, warping, etc, it should be given a separate repo. We create a new repo like so:

Using docker you can create a new repo:
```
% docker exec CONTAINER_NAME dvid repos new Dataset1 "Dataset for testing DVID use"
```

Now we can create the dataset:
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
```
    % docker exec CONTAINER_NAME dvid repo c7 delete grayscale
```
Deletions are asynchronous so while it the command returns immediately and you will no longer be able to see the data instance on the web console, the actual deletion of key-value pairs may take some time depending on the size of the data instance.

#### Label Data Upload

Label data, unlike grayscale image data, has a variety of forms tailored to particular use cases.  Label data is usually ingested from a series of 64-bit label images, which can be stored in RGBA form or as compressed raw data.

But before we load the images, we need to create the data instances that will hold labels.

## Creating label data instances

To create a data instance to hold a volume of data where each voxel could be a different label, use the *labelblk* data type.  You can do it like this:
```
    % docker exec CONTAINER_NAME dvid repo c7 new labelblk labels
```
The command above creates a new labelblk instance named "labels" at UUID c7.  The API/commands for a *labelblk* type is similar to uint8blk since they both operate on 2d and 3d images.  In the case of labelblk, though, each voxel has a 64-bit label instead of the 8-bit intensity in uint8blk types.  

Sparse volumes are an alternative representation of labelblk that accelerate operations on particular labels.  For example, you can quickly merge two labels or split some set of voxels off into another label.  Let's make an instance of *labelvol*, the sparse volume data type:
```
    % docker exec CONTAINER_NAME dvid repo c7 new labelvol bodies
```
The command above creates a new labelvol instance named "bodies" at UUID c7. 

Basically, the labels (labelblk type) and bodies (labelvol type) data instances are different views of the same label data.  If you want to read and write 2d/3d label images, you use the "labels" labelblk instance.  If you want to operate on a particular label, no matter where it sits in the entire data volume, you use the "bodies" labelvol instance.

We also want the two data instances to sync with each other so that changes in one will be reflected in the other.  For that, we have to tell DVID to sync via a "sync" HTTP request.  This can be easily done using the [httpie command](https://github.com/jkbrzt/httpie) (or *curl*, not shown):

    % echo "{\"sync\": \"bodies\"}" | http http://path-to-dvid/api/node/c7/labels/sync
    % echo "{\"sync\": \"labels\"}" | http http://path-to-dvid/api/node/c7/bodies/sync

We POST a JSON message to the *labels* sync endpoint telling that data instance to sync with the *bodies* instance.  We also POST a JSON message to the *bodies* sync endpoint telling that data instance to sync with the *labels* instance, thereby establishing reciprocal syncs.  In each case the JSON takes the form:

    {"sync": "some-instance,another-instance,last-instance"}

### Loading Label Data

Label data is commonly ingested from a series of RGBA-encoded images.  An example:
```
    %  docker exec CONTAINER_NAME dvid node c7 labels load 0,0,0 /path/to/labels/*.png
```
The above command loads a sequence of PNG images into the "labels" labelblk instance created above, where the first PNG loaded has top left corner at (0,0,0), the second PNG has top left corner at (0,0,1), etc.
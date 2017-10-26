Here is an example on how to use intern to communicate between the BOSS database and DVID database.

First of all you should import all necessary packages:

import intern
from intern.remote.boss import BossRemote
from intern.resource.boss.resource import ChannelResource
from intern.remote.dvid import DVIDRemote
import matplotlib.pyplot as plt
import numpy as np

With both the BossRemote and DVID remote you can quickly exchange data between the BOSS and DVID.

In the example below, we first download data stored on a DVID local store using intern:

#DVID Data fetch:
dvid = DVIDRemote({
	"protocol": "http",
	"host": "localhost:8000",
	})
volumeD = dvid.get_cutout(
	dvid.get_channel("UUID","grayscale"),
	[2300,4600],[2300,4600],[1380,1390]
	)

NOTICE: In this case we are accessing data from a local server created as instructed in section: ”Setting up a local DVID server”. If you are accessing data from another host, then make sure replace “localhost:8000” with the known API. 
volumeD is a 3-dimensional numpy array which we can now upload to the BOSS:

# Create or get a channel to write to
chan_setup = ChannelResource(
    CHAN_NAME, COLL_NAME, EXP_NAME, 'image', 'Example channel.', datatype='uint16')

#Chekc if the channel exists, if it does this will set your actual channel to be the found channel, if it doesn’t then a new one will be created.
try:
    chan_actual = rmt.get_project(chan_setup)
except HTTPError:
    chan_actual = rmt.create_project(chan_setup)


# Ranges use the Python convention where the number after the : is the stop
# value.  Thus, x_rng specifies x values where: 0 <= x < 8.

Print(volumeD.shape())

#Look at the output values and set them inside in for xs, ys and zs

x_rng = [0, xs]
y_rng = [0, ys]
z_rng = [0, zs]


# Note that the numpy matrix is in Z, Y, X order.
data = numpy.random.randint(1, 3000, (5, 4, 8))
data = data.astype(numpy.uint16)


# Upload the cutout to the channel.
rmt.create_cutout(chan_actual, 0, x_rng, y_rng, z_rng, data)
Once uploaded, we can add annotations to the data and re-upload to BOSS. More information can be found here: https://github.com/jhuapl-boss/intern/blob/master/examples/cutout_ex.py

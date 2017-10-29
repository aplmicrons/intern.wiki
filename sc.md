```
boss = BossRemote({
    "protocol": "https",
    "host": "api",
    "token": "token",
})
volumeB = boss.get_cutout(
    boss.get_channel("channel", "collection", "experiment"), 
    resolution,[xstart, xstop], [ystart, ystop], [zstart, zstop],
)
```


```
dvid = DVIDRemote({
	"protocol": "http",
	"host": "localhost:8000",
})
volumeD = dvid.get_cutout(
	dvid.get_channel("UUID","grayscale"),
	[xstart,xstop],[ystart,ystop],[zstart,zstop]
)
```
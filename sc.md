```
boss = BossRemote({
    "protocol": "https",
    "host": "api",
    "token": "token",
})
volumeB = boss.get_cutout(
    boss.get_channel("channel", "collection", "experiment"), resolution,
    [xstart, xstop], [ystart, ystop], [zstart, zstop],
)
```
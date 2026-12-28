# ffmpeg: clips made from JPG and PNG frames can differ in colour

I made one clip from JPG frames and one from a PNG, then joined them. The dark background got visibly greyer at the cut.

`ffprobe` showed why:

```
ffprobe -v error -show_entries stream=pix_fmt,color_range -of csv clip.mp4
a.mp4: yuvj420p,pc         # from JPG: full range
b.mp4: yuv420p,unknown     # from PNG: normal video range
```

Joining with `-c copy` keeps both as they are, and the player reads one of them wrong.

Give both clips the same range and matrix:

```
-vf "scale=out_range=tv:out_color_matrix=bt709,format=yuv420p" -color_range tv -colorspace bt709
```

To check, compare one background pixel from each part. Mine are now the same.

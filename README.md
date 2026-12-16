# RSVIM Assets

- [Imagemagick](https://imagemagick.org/): convert `src.svg` to `dst.png` with: `magick -density 960 src.svg dst.png`
- [ffmpeg](https://www.ffmpeg.org/): convert `src.mp4` to `dst.webm` with: `ffmpeg -hide_banner -loglevel error -y -i src.mp4 -map 0:v:0 -c:v libsvtav1 -crf 50 -preset 6 -an -sn -dn -map_metadata -1 dst.webm`

Welcome to the Random wiki!

##Shell script to upload all frames for identification to the facebox docker image
`#!/bin/sh

for frame in *.png
do
curl -X POST -H "Content-Type: multipart/form-data; charset=utf-8" -H "Accept: application/json; charset=utf-8" -F "file=@/Users/<file location>/$frame" http://localhost:8080/facebox/check >> outputname.json;
sleep 1
done

Useful commands for ffmpeg
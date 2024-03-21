To reproduce the results published in the paper the instructions below can be followed.
1. Download test videos from [https://tinyurl.com/inter4KUHD](https://tinyurl.com/inter4KUHD)
2. Decode MP4 video into YUV using any H.264 standard decoder. We used FFmpeg tool.
 
`ffmpeg -i video_name.mp4 -y video_name.yuv`

3. Run the EVCA tool to get complexity features.

`python3 main.py -i video_name.yuv -r 3840x2160 -c video_name.csv`

4. Encode YUV files using HEVC encoder at fixed QP.

`ffmpeg -s 3840x2160 -r 60 -i video_name.yuv -c:v libx265 -qp 22 -y video_name_encoded.mp4`

5. Calculate correlation between the encoded video bitrate and the results extracted from EVCA output.
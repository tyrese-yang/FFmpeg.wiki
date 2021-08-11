ffmpeg支持webrtc直播拉流
## 编译
```
git checkout webrtc-stream
./configure --enable-static --enable-pic\         
        --disable-encoders --enable-encoder=aac --enable-encoder=libx264 --enable-gpl --enable-libx264 --enable-encoder=libx265  --enable-libx265 \
        --disable-decoders --enable-decoder=aac --enable-decoder=h264 --enable-decoder=hevc  \
        --disable-demuxers --enable-demuxer=aac --enable-demuxer=mov --enable-demuxer=mpegts --enable-demuxer=webrtc_stream --enable-demuxer=flv --enable-demuxer=h264 --enable-demuxer=hevc --enable-demuxer=hls  \
        --disable-muxers --enable-muxer=h264  --enable-muxer=flv --enable-muxer=f4v  --enable-muxer=mp4\
        --disable-doc
make -j8
```
## 使用
### 播放
```
./ffplay "webrtc://172.18.22.204/live/testyxf" -api "http://172.18.22.204:8080/rtc/v1/play/"
```
### 查看视频信息
```
./ffprobe_g "webrtc://5664.liveplay.myqcloud.com/live/5664_harchar1" -api "http://webrtc.liveplay.myqcloud.com/webrtc/v1/pullstream"
```
## TODO
- [ ] DTLS
- [ ] H265
- [ ] OPUS
- [ ] rtcp
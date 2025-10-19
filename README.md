# jetson-deepstream

Test with gstreamer
```
gst-launch-1.0 rtspsrc location=rtsp://admin:abcd1234@192.168.31.96:554/Streaming/Channels/101 latency=100 protocols=udp ! rtph264depay ! h264parse ! nvv4l2decoder ! nv3dsink
```

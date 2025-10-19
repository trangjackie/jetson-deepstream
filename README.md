# jetson-deepstream

Test with gstreamer
```
gst-launch-1.0 rtspsrc location=rtsp://admin:abcd1234@192.168.31.96:554/Streaming/Channels/101 latency=100 protocols=udp ! rtph264depay ! h264parse ! nvv4l2decoder ! nv3dsink
```

Addition lib, packages
```
sudo apt install python3-gi python3-dev python3-gst-1.0 python-gi-dev git meson
sudo apt install libgstrtspserver-1.0-0 gstreamer1.0-rtsp
sudo apt install libgirepository1.0-dev
sudo apt install libcairo2-dev
pip install pyds
```

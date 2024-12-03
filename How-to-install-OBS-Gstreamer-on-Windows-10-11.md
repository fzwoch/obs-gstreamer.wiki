Special thanks to https://community.ptzoptics.com/s/article/Using-OBS-I-get-a-lot-of-latency-using-the-RTSP-feed-from-my-camera for giving the initial idea for this guide. 

My steps:

    1. Copy the latest stable obs-gstreamer.dll from
   https://github.com/fzwoch/obs-gstreamer/releases/ (Windows)

 to 

PathToOpenBroadcasterSoftware\obs-plugins\64bit\

   2. Unzip the  download, open it and copy the file to your OBS Plugins (64 bit) folder.

    3. Download and Install the following
https://gstreamer.freedesktop.org/data/pkg/windows/1.24.9/mingw/gstreamer-1.0-mingw-x86-1.24.9.msi

    4. Search for "Edit the System Environment Variables"  to open System Properties.
![image](https://github.com/user-attachments/assets/b5ed6991-edec-4d2d-8096-67994be4aa2d)


    5. Click the "Environmental Variables" Window. 
    6. Find the listing that says "Path", and click Edit.
![image](https://github.com/user-attachments/assets/71825fde-a7b4-4541-9057-0e8ae284f2b7)


    7. Click "New" then enter the path as it appears on your machine to get to the GStreamer bin folder.

For example: C:\gstreamer\1.0\mingw_x86_64\bin\
![image](https://github.com/user-attachments/assets/93772717-e5ef-44f9-8eb2-d9f2c791bc3b)



    8. Open up OBS and go to add a source, you should see GStreamer as an option. For pulling in the camera feed, use this string: 

rtspsrc location="rtsp://admin:[admin@192.168.14.114](mailto:admin@192.168.14.114):554/1" latency=0 buffer-mode=auto ! rtph264depay ! h264parse ! d3d11h264dec ! video.

There is also the ability to decode using h265 if that is more ideal for your environment, see the video page of the wiki for that info.

Please feel free to fix the formatting on this guide, I threw it together quick. 
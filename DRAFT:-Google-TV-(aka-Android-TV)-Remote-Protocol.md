This page explains how we can pair with a remote Android/Google TV to then send command (like changing the channel, the volume, etc).

Port to use: 6466

To know more about the Android TV, we can enter the below Linux command:
> openssl s_client -connect ANDROID_TV_IP:6466 -prexit -state -debug
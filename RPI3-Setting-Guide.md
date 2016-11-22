## RPI3에 Ubuntu Mate 16.04 LTS 설치하기

1. 하기 사이트 방문   
[https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/)

2. 해당 페이지에서 UBUNTU MATE를 Click   
![Download Page](https://github.com/lgicuswave/rpi3/blob/master/img/ubutu_mate.png)

3. 해당 페이지 중간에 "Download Ubuntu MATE" Click   
![Download](https://github.com/lgicuswave/rpi3/blob/master/img/ubutu_mate_download.png)

4. Ubuntu MATE 16.04 LTS 다운로드   
![https://github.com/lgicuswave/rpi3/blob/master/img/ubutu_mate_download_LTS.png](https://github.com/lgicuswave/rpi3/blob/master/img/ubutu_mate_download_LTS.png)

5. Download 완료 후   
   + Windows 일 경우   
   `7-Zip to extract the image.`   
   `Win32 Disk Imager to write the image.`   

   + Linux 일 경우   
   `sudo apt-get install gddrescue xz-utils`   
   `unxz ubuntu-mate-16.04-desktop-armhf-raspberry-pi.img.xz`   
   `sudo ddrescue -D --force ubuntu-mate-16.04-desktop-armhf-raspberry-pi.img /dev/sdx`   


참고링크 : [Raspberry pi 2에 Ubuntu MATE15.04 LTS 설치하기](http://www.spacek.xyz/mle/?p=330)
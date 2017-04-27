Very good article, especially for Raspberry pi3
http://www.oodlestechnologies.com/blogs/Record-Audio-on-Raspberry-Pi-3-using-audio-sound-card

Remember to restart (unplug+replug) the pi after resin has updated/started the container, as restarting the container won't change OS configurations (Audio Card)

Useful commands:
      #list connected usb devices 
      lsusb

      #list current audio modules (note 0 is default audio and 1 is secondary)
      cat /proc/asound/modules



Note: 
for industrialisation purposes:
- added a conf file on the repo "alsa-base.conf"
- modified the Dockerfile witth the following line:

      # Copy alsa-conf file to etc dir to setup usb audio sound card as default
      COPY ./alsa-base.conf /etc/modprobe.d/alsa-base.conf

Test audio file:
      wget http://www.freespecialeffects.co.uk/soundfx/sirens/police_s.wav      
      sudo aplay police_s.wav


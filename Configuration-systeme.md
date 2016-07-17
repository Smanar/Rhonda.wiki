Pour ceux qui utilisent le meme adaptateur usb que moi.
>nano /etc/asound.conf   

Va donner
```
pcm.!default {
    type plug
    slave {
        pcm "hw:1,0"
    }
}
ctl.!default {
    type hw
    card 1
}
```

>cat /proc/asound/modules   

```
 0 snd_bcm2835
 1 snd_usb_audio
```
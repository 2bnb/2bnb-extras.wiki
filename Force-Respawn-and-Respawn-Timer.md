This Zeus module respawns all dead players within a few seconds, and can be found under `Modules -> 2BNB Modules -> Force Respawn All`.

# Which timer is used?
Since the way the module works, is by altering the respawn time of all players, once used the timer is reset to either:

1. "Respawn Delay", found under `Attributes -> Multiplayer... -> Respawn -> Respawn Delay`
> On mission start, this "Respawn Delay" setting is imported into the "Respawn Timer" if the "Respawn Timer" is not already set
2. "Respawn Timer", found under `Addon Options -> 2BNB Zeus -> Respawn Timer (in seconds)`

At the beginning of a mission, the "Respawn Delay" is imported into the "Respawn Timer" only if the "Respawn Timer is not already set. So basically, as a mission maker, you only have to edit one or the other. It'll sort itself out after that.

To change the Respawn Timer on the fly, any Zeus can ACE interact whilst in Zeus, and go `Zeus -> 2BNB Tools -> Respawn Timer`. This will bring up a timer dialogue to let you change the time. Use the slider or the scroll wheel on your mouse to adjust the time. See more [Changing Respawn Timer On-the-Fly](https://github.com/2bnb/2bnb-extras/wiki/Force-Respawn-and-Respawn-Timer#Changing-Respawn-Timer-On-the-Fly).

## Changing the settings

1. "Respawn Delay":  
<img src="https://image.prntscr.com/image/v4K6ECoWRaa8oxPNpkdeXA.png" alt="" height="600em" />

2. "Respawn Timer":  
![](https://image.prntscr.com/image/dzNN7JxtQAeVPNZq5Tpcsw.png)

# Changing Respawn Timer On-the-Fly
Interaction: `Zeus Actions -> 2BNB Tools -> Respawn Timer`  

<p align="center">
<img src="https://image.prntscr.com/image/Fb6kIGp_TkeFXxSGFeYNtQ.png" alt="" />
<img src="https://image.prntscr.com/image/Qt-9rKxxQK2vuCjvoS--YQ.png" alt="" style="width: auto;height: 100%;" />
</p>

> The timer UI currently says "Explosive Timer", just ignore that, it's a mistake that will be fixed soonTM.

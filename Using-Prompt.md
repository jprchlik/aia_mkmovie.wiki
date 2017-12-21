Prompt is one of the coolest parts of this incarnations of aia_mkmovie. Prompt lets you set the color pallet and select a cutout region dynamically. Therefore, it is useful when creating a 3 color image of some event on the sun.  


_st_time = ['2017/09/06 08:00:00']_  
_en_time = ['2017/09/06 18:00:00']_  

_base = am.aia_mkmovie(st_time[i],en_time[i],[304,171,193],cadence='1m',nproc=1,prompt=True,synoptic=False,rotation=False,color3=True,download=False,local=True,archive='working/')_  
_base.run_all()_  

Dynamic Region selection example:  
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/7v3e1loBAWs/0.jpg)](https://www.youtube.com/watch?v=7v3e1loBAWs)

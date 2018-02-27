The procedure is nearly the same as a [single frame full sun movie](https://github.com/jprchlik/aia_mkmovie/wiki/Creating-a-Single-Panel-Full-Sun-Movie); however, you need to set goes and wind parameters to True. While you may set only the goes parameter to True, the wind parameter cannot be True unless goes is True.


import aia_mkmovie as am

st_time = '2017/08/31 00:00:00'

en_time = '2017/09/12 00:00:00'

base = am.aia_mkmovie(st_time,en_time,193,cadence='12h',nproc=1,synoptic=False,download=False,prompt=False,rotation=False,local=True,goes=True,wind=True,
                       archive=st_time[0:16].replace('/','').replace(':','').replace(' ','_')+'_171_193_304_131/raw/')__


Setting the wind and goes parameters creates a movie like the one below:


[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/daZNKEfHoXM/0.jpg)](https://www.youtube.com/watch?v=daZNKEfHoXM)


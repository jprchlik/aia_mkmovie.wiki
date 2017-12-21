Sometimes one is all you really need. Below is a brief example of how to run a movie over a single SDO/AIA wavelength, assuming you already download the Level1 SDO/AIA files.

_import aia_mkmovie as am_

_st_time = '2017/08/31 00:00:00'_  
_en_time = '2017/09/12 00:00:00'_

_base=am.aia_mkmovie(st_time,en_time,193,cadence='12h',nproc=1,synoptic=False,download=False,prompt=False,rotation=False,local=True,archive=st_time[0:16].replace('/','').replace(':','').replace(' ','_')+'_171_193_304_131/raw/')_  
_base.run_all()_

After running base.run_all() the python terminal will print the following:  
**Modifying file 20170831_0000_193/working/AIA_20170831_120004_0193.png**  
**Modifying file 20170831_0000_193/working/AIA_20170901_000004_0193.png**  
**Modifying file 20170831_0000_193/working/AIA_20170901_120004_0193.png**  
...  
**Modifying file 20170831_0000_193/working/AIA_20170911_120004_0193.png**  


After the program finishes creating the png files, the program runs ffmpeg on the files in order of date. ffmpeg outputs the movie in the current working directory in the format YYYYMMDD_HHMM.mp4 (e.g. 20170831_0000.mp4) for your viewing pleasure (e.g. below)

[![IMAGE ALT TEXT](http://img.youtube.com/vi/S7Y7QwLwNH8/0.jpg)](http://www.youtube.com/watch?v=S7Y7QwLwNH8  "Video Title")

N.B.
The archive is the local location of SDO/AIA fits files. Here I downloaded a set of fits files to 20170831_0000_st_time_171_193_304_131/raw/ [or st_time[0:16].replace('/','').replace(':','').replace(' ','_')+'_171_193_304_131/raw/'].
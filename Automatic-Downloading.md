Since the full resolution SDO/AIA archives no longer exists at SAO, I included an automatic download option in aia_mkmovie. The automatic download option uses drms. The module drms consistently produced the correct set of requested data, therefore I prefer using drms over download options in sunpy. The drms module queries [Joint Science Operations Center (JSOC)](http://jsoc.stanford.edu/) for solar images. A standard JSOC query may be a bit rough for the uninitiated, so I wrote aia_kmovie movie to automatically download files when you set the email and download parameters. *Note: JSOC AIA level 1 data runs on average 5 days behind, thus you cannot use the module for near real time observations.*

There are a few caveats when using JSOC for downloading. First, there is a limit to the number of requested files. Therefore, aia_mkmovie may fail even through drms even though everything else is correct. Second, there is file size limit in JSOC queries. The drms module does not respond properly to this error, so you get a hard error from JSOC specifying the file size is too large. In order to get around either error you need to do one of a few things:
    1. Increase your time cadence
    2. Decrease your requested time span
    3. Use only a single wavelength
    4. Use JSOC to download one wavelength at a time to an archive directory and set the local keyword to True and the download keyword to False.

Below is a query where the download keyword works:  


>python\> import aia_mkmovie as am  
>python\> st_time = '2017/07/04 00:00:00'  
>python\> en_time = '2017/09/14 00:00:00'  
>python\> base = am.aia_mkmovie(st_time,en_time,211,cadence='12h',nproc=1,synoptic=False,download=True ,prompt=True ,rotation=True ,local=True,email='your.email@email.com')  
>python\> base.run_all()  
                

Now an example of the code in action:  
[![IMAGE ALT TEST](http://img.youtube.com/vi/FXoiBxEoB4Y/0.jpg)](https://youtu.be/FXoiBxEoB4Y "Video Title")

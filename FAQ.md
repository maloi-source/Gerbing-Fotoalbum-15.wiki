### 1. Why is a data base more efficient as an ingenious folder structure or as thumbnail overviews or as an IPTC fulltext search?

Among the advantages of an image data base software are: creating custom keyword fields, the use of stored queries, diverse combinations when searching for keywords with AND, OR, NOT. GERBING Fotoalbum can import keywords from EXIF or IPTC fields but also write back database keywords into IPTC fields. Thus you do not need third-party software for generating metadata.

### 2. Must I know how a data base works?

No, however it is no fault because you then better understand the power of the program and can better use the functions for finding. GERBING fotoalbum uses a Microsoft Access data base or a sql server data base. There is no need to have installed Microsoft Access on your computer to run GERBING Fotoalbum. Only a few expert tasks can not be executed without an installed Microsoft Access. To run the sql server version you must have installed a Microsoft sql server.

### 3. Must I really provide every photo/video with keywords?

Yes, but you can assign the keywords groupwise which are same for a group of files with the tool Fotosmdb -> Check3 or just with Drag&Drop from the Windows Explorer. The standard data base fields are 'year situation location country people comment'. You do not need to deliver keywords for each data base field. In the extreme case you can let empty all data base fields, but it will be difficult then to find a certain photo/video.


### 4. What does 'free keywords' mean?

'Free keywords' means, you need not to define the keywords in a previous step. For example you can allocate a whole series of 'free keywords' to the field 'situation', as '10th anniversary class reunion goethe school'. You can define user defined keyword fields.

### 5. How to edit keywords?

You can edit the keywords (new, change, delete) of the files easily directly in a [filename list](https://drive.google.com/file/d/14nWHUQSiw20u_zkWTk0iKoWolWPU1yHy/view). In the list window you see many lines, one line and optionally one thumbnail for every photo/video. You must have write access to edit keywords.

### 6. How do I use the keywords for finding?

At the program start you see a [search mask](https://drive.google.com/file/d/14hMzebCKMf-AGXHmmew-6uMjUwtLL2z3/view) with fields, where you shall enter your keywords. If you enter nothing, you find all files which there are in the data base. If you enter keywords, you only find the files which are described by these keywords. The user has the choice, whether he looks for free keywords or only for keywords which guaranteed are available. When you enter keywords into the search mask you can choose whether the keywords shall be connected by 'OR' or by 'AND'. Default is 'AND'. Additionaly you can search by 'AND' for the file date or part of the filename.

### 7. Can I show the found fotos/videos automatically as diashow?

Yes, of course. There is an automatic for ongoing photos (slideshow, diashow) or for videos (interactively arranged film).

### 8. May I afterwards move or copy my files and the data base on another location?
 
Yes, to move the files including data base on CD or DVD or USB stick or network drives is possible without a loss of synchronisation between the files and the data base and you can also work with the CD or DVD or USB stick directly. If you move all files including the data base to a network drive you can for example create a central photo archive for all members of your company.

### 9. Why has the program no colored surface and hardly menus but is operated mainly by pressing keys?
 
The program has an 8-year maturity time from 1997 to 2005 behind itself before it was introduced to the public. In this maturity time the program was judged again and again by its users (programmer colleagues, friends, members of the family), examined and rubbed smooth, with the result:

* we do not want and need functions, for which there is already different software.
* we want to see photos on the screen, which fill out the screen and therefore no title bars and no menu bars.
* we want to come to the result with few mouse clicks or keystrokes.

### 10. Are there zoom functions?
Yes, you can zoom in or zoom out and you have a square zoom. The square zoom works, as the name already says by cooperation of the user who draws a rectangle in the image with the mouse. This happens by clicking and holding the left mouse button and moving at the same time in direction from left to right and from top to bottom. At this a hatched rectangle is drawn. The content of the rectangle is displayed zoomed.

### 11. Is there a version for Mac OS?
 
No, is not intended also.

### 12. What is the content of the package GERBING fotoalbum?
 
* BatchHistogramCorrection.exe program for histogram correction for pale images in batch mode
* BatchHistogramCorrection.chm associated help file
* Diashow.exe program to display fotos without the use of a data base
* Diashow.chm associated help file
* fotos.exe Program for looking for fotos/videos in the data base and to display them
* Fotos.chm associated help file
* Fotosmdb.exe Tool to 'Create new data base records' in the data base (with Drag&Drop) and to examine for valid contents
* Fotosmdb.chm associated help file
* RenamMdb.exe Tool Tool to the simultaneous and corresponding change of filename of Fotos/Videos both in the data base and in the folder
* RenamMdb.chm associated help file

### 13. I suspect that the data base unnecessarily increases itself, can I do something against this? 
It is a known behaviour of a Microsoft Access data base that it blows up after some time. If you suspect this, start 'Fotos.exe' and end the program immediately by clicking the close cross. You get some reference values for a better assessment here. A data base with 10.000 records is about 2,5 MB large, a data base with 50.000 entries is about 12,0 MB large.

### 14. Can I relocate my fotoalbum to another hard drive or to another computer?
 
* 14.1.Tip for the relocation of a fotoalbum from one location to another on the same computer:  Another location can be a different hard drive, an external hard drive, an USB stick, a drive on the network. You must observe the rules of the trinity than you can move or copy the fotoalbum by the windows explorer to the new location. That is all you have to do. If you run 'fotos.exe' from the new location, it just has to work as at the old location.
* 14.2.Tip for the relocation of a fotoalbum from one computer to another:  This is basically the same as the relocation of a fotoalbum from one location to another on the same computer. If on the other computer is not yet installed 'GERBING Fotoalbum', you must install the program, i.e. you must run the installation file. Select at any case a destination folder other than the location of the relocated fotoalbum.

### 15. I am using other software for archiving my photos but I want to change to a database software and want to use GERBING Fotoalbum. I have about 20,000 fotos  scattered on the computer.
 
See steps(https://github.com/maloi-source/Gerbing-Fotoalbum-15/wiki/Steps-from-photographing-to-depositing-the-new-photos-videos-in-the-GERBING-Fotoalbum). The most important step is that you combine all photo/video files below one folder (fotoalbum folder). Under the fotoalbum folder you should create year folders (four-digit years) under the year folders you can but do not need to create other folders. In the fotoalbum folder must run GERBING Fotoalbum or must be installed there. You then create the database quite easily, if your photos contain IPTC fields. If this is not the case, you should create the database step by step by the function Check3 of the tool Fotosmdb. Step by step take a group of photos that can be described with the same keywords. You do this until the function Check3 does not report errors. If you then want to attach individual key words to your photos, you have to either scroll through the fotoalbum or search at first for known keywords.

### 16. I have many photos with geotags (GPS positions). Can I search for them with GERBING Fotoalbum?
 
Yes, under the following conditions:

* 16.1. When you add new geo-tagged photos into the database you need to define from which EXIF field the fields GPSLatitude or GPSLongitude should be filled, eg EXIF-​​GPSLatitude and EXIF-GPSLongitude.

* 16.2. You can also subsequently let fill the fields GPSLatitude and GPS Longitude, use menu File... -> field update by repeated import. The GEO-position can be assigned not only to JPG photos, but to each record in the database. This is done via the menu File ... -> Enter GEO-Position. GEO positions inserted in this way can, in the case of JPG photos, be transferred to the photos with the tool Fotosmdb -> EXIF/IPTC.... 

* 16.3. When searching, you have to search for the user defined database fields GPSLatitude and GPSLongitude. This is done via the button 'user defined fields ...' -> [search photos with GEO position](https://drive.google.com/file/d/14nNIhnv4GNKcig12n8ZtcFQMwYKobF1r/view) -> then draw a rectangle with the mouse on a Map Neck you selected. The photos then found are from this area. 

### 17. How can I open various Fotoalbums from the desktop?
 
There are two variants:
* 1. You click on the desktop icon 'GERBING Fotoalbum' while holding down the Shift key. Then a window opens where you must select the fotos.mdb.
* 2. You create yourself a shortcut for each fotos.exe you want  to open from the desktop. This is done using the right mouse button. 
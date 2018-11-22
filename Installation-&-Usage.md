SorTA requires Python v3 to run.


##### Specify path to sort:<br>
`user@host: sorta.py -p "c:/files/videos/shows"`

##### Automatically sort current working directory:<br>
`user@host: sorta.py `

##### Custom Show if sorTA fails to sort, will check if filename with xyz exists and make folder:<br>
`user@host: sorta.py -s xyz`<br>
`user@host: sorta.py -s "xyz twt"`<br><br>
Separate with : symbol for multiple shows<br>
`user@host: sorta.py -s "xyz1:xyz2:xyz3"`

##### Queue Episodes for watching inside season folder, e.g /XYZ/Season 1/Episodes/FILES DROPPED HERE:<br>
Folder called Episodes is automatically created within season folder and all files will move to that<br>
`user@host: sorta.py --qe`


##### For moving movies to custom location<br>
`user@host: sorta.py --addloc`


##### Move movies to the user specified location<br>
`user@host: sorta.py -m`
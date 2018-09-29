SorTA requires Python v3 to run.

Specify path to sort:

```sh
user@host: sorta.py -p "c:/files/videos/shows"
```
Automatically sort current working directory:
```sh
user@host: sorta.py 
```
Custom Show if sorTA fails to sort, will check if filename with xyz exists and make folder:
```sh
user@host: sorta.py -s xyz
```
Queue Episodes for watching inside season folder, e.g /XYZ/Season 1/Episodes/'''FILES DROPPED HERE''':
```sh
user@host: sorta.py -qe
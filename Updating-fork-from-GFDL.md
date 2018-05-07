1. Clone the repo 

`git clone --recursive https://github.com/EMC-MOM6/MOM6`

`cd MOM6`

2. Checkout branch EMC-DEV: 

`git checkout --track origin/EMC-DEV`

3. add GFDL as a remote:

`git remote add GFDL https://github.com/NOAA-GFDL/MOM6`

4. Fetch the updated code from the GFDL remote: 

`git fetch GFDL`

5. Merge the desired change from GFLD using the specific hash from that commit (in this example 12345): 

`git merge 12345`

7. Push change to origin (https://github.com/EMC-MOM6/MOM6) 

`git push origin`

If you just want to update dev/master or dev/gfdl to sync it with GFDL's fork see: 
https://help.github.com/articles/syncing-a-fork/
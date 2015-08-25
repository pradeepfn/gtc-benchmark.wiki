### Good read on module load on stampede

[slide deck on stampede module load](http://www.cac.cornell.edu/education/training/StampedeJune2013/Envi.pdf)


### Stampede Pre-requisites

netcdf install 

`module load netcdf/4.3.2`
 module save gtcenv


### compile code

module restore gtcenv  
make clean  
make  

### debug environment

* Use [idev](https://portal.tacc.utexas.edu/software/idev) tool to create interactive session.  
     `idev -m 30`
* Use login node to compile the code

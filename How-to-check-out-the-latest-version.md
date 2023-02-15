As of July 26, 2022  
These commands will clone and build the most recent release of QuickChem:  

mkdir QUICKCHEM_2022-07-26  
cd QUICKCHEM_2022-07-26/  
git clone git@github.com:GEOS-ESM/GEOSgcm.git  
cd GEOSgcm/  
git checkout remotes/origin/feature/mmanyin/QUICKCHEM_v1  
parallel_build.csh -mepo -walltime 00:50:00 -q debug -account s1043 -no-tar  
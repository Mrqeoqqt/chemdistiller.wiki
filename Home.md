### Welcome to the chemdistiller wiki!

This is an open source Mass Spectra software, extended from **ChemDistiller(https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/bty080/4852828)** developed by Dr.Ivan Laponogov(i.laponogov@imperial.ac.uk) and his group, which you can find source code as well as more detailed infomation on website <https://bitbucket.org/iAnalytica/chemdistillerpython/>.

**"ChemDistiller is the high-throughput annotation engine for tandem MS spectra annotation." As is quoted on her homepage.**

### Package Dependecy:
1. `h5py` can be installed in Anaconda environment by calling:  
   `conda install -c anaconda h5py`
2. `scipy` can be installed in Anaconda environment by calling:  
   `conda install scipy`
3. `numpy` can be installed in Anaconda environment by calling:  
   `conda install numpy`
4. `pandas` can be installed in Anaconda environment by calling:  
   `conda install pandas`
5. `rdkit` is also suggested but not compulsory for this software.

### Acknowledgements:  
1. modify "html_report.py" and change the counting way displayed on output ".html" files to start by "1".  
2. a few ".gitignore" files to ignore the directory "SVMs/" and "DBs" when uploading to eliminate the whole repository under 300MB. These two directories should be created by users. I apologize for all inconvenience that I have brought with. **Databases can be downloaded from <https://www.mediafire.com/folder/v5l4380gqbvie/DBs> to "<your_local_chemdisdiller_folder_name>/DBs", and SVMs can be downloaded from <https://www.mediafire.com/folder/v4lb8s2nns9c6/SVMs> to "<your_local_chemdisdiller_folder_name>/SVMs".** Note that these data sources may have individual restrictions regarding commercial use and do not forget to properly cite the original databases as well as ChemDistiller(https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/bty080/4852828) in your publications.  
3. I created a new local repository and copied almost the same files and directories except what I have mentioned above from the original one, which I cloned from ChemDistiller Bitbucket homepage, in order to initialize the ".git" directory because that of the original one is too large for uploading and I have no idea of what else I can do to handle this problem. It may lead to logs of all updates and former versions that Dr.Ivan Laponogov(i.laponogov@imperial.ac.uk) and his group have made deleted.   
4. More modifications will be updated in the future.

### Citation:
1. Ivan Laponogov, Noureddin Sadawi, Dieter Galea, Reza Mirnezami & Kirill A. Veselkov. ChemDistiller: an engine for metabolite annotation in mass spectrometry (2017) submitted. 
### License:
The code is released under permissive BSD type license.
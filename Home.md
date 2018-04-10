### Welcome to the ChemDistiller wiki!

ChemDistiller is a high-throughput annotation engine for tandem mass spectra. This is an open source software developed by Dr. Ivan Laponogov and Dr. Kirill Veselkov. It is forked from the original **[ChemDistiller](https://bitbucket.org/iAnalytica/chemdistillerpython/)** repository. The associated [publication](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/bty080/4852828) can be found in Oxford Bioinformatics. 



### Package Dependecies:
1. `h5py` can be installed in Anaconda environment by calling:  
   `conda install -c anaconda h5py`
2. `scipy` can be installed in Anaconda environment by calling:  
   `conda install scipy`
3. `numpy` can be installed in Anaconda environment by calling:  
   `conda install numpy`
4. `pandas` can be installed in Anaconda environment by calling:  
   `conda install pandas`
5. `rdkit` is also suggested but not compulsory for this software:  
   `conda install -c rdkit rdkit`

### Acknowledge:  

I apologize for all inconvenience that I have brought with. **Databases can be downloaded from <https://www.mediafire.com/folder/v5l4380gqbvie/DBs> to "<your_local_chemdisdiller_folder_name>/DBs", and SVMs can be downloaded from <https://www.mediafire.com/folder/v4lb8s2nns9c6/SVMs> to "<your_local_chemdisdiller_folder_name>/SVMs".** Note that these data sources may have individual restrictions regarding commercial use and do not forget to properly cite the original databases as well as ChemDistiller(https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/bty080/4852828) in your publications.

### Change Log:
1. modified "html_report.py" and changed the numbering to be displayed on the output ".html" files to start with "1".  
2. in order to create a git repository, a ".gitignore" files has to be created to ignore the directories "SVMs/" and "DBs/" when uploading to keep the size of the whole repository under 300MB. These two directories should be created by users.   
3. created a new local repository and copied almost the same files and directories except what have been mentioned above from the original one, which I cloned from ChemDistiller Bitbucket homepage, in order to initialize the ".git" directory because that of the original one is too large for uploading.  

### Citation:
1. Ivan Laponogov, Noureddin Sadawi, Dieter Galea, Reza Mirnezami & Kirill A. Veselkov. ChemDistiller: an engine for metabolite annotation in mass spectrometry (2017) submitted. 

### License:
The code is released under permissive BSD type license.
Only source code is included in this repository. You can follow the directions below to obtain data for a specific domain:

* **YouTube**: Download the [*YouTube Dataset*](http://mlg.ucd.ie/yt/).
    * Follow the preprocessing steps in the `independent/data/youtube/readme.md` file.
* **Twitter**: The tweet ids for the [*HSpam14 Dataset*](https://www.ntu.edu.sg/home/axsun/datasets.html) can be downloaded, but will then need to be hydrated to gain access to the actual content.
* **SoundButt**: Please email Jonathan Brophy at jbrophy@cs.uoregon.edu to request this dataset.

The default directory structure of this application is as follows:

|-root  
&nbsp;&nbsp;  |-analysis  
&nbsp;&nbsp;  |-app  
&nbsp;&nbsp;  |-docs  
&nbsp;&nbsp;  |-experiments  
&nbsp;&nbsp;  |-independent  
&nbsp;&nbsp;&nbsp;&nbsp;    |-data  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      |-\<domain1\>  
&nbsp;&nbsp;&nbsp;&nbsp;    |-scripts  
&nbsp;&nbsp;  |-one_off  
&nbsp;&nbsp;  |-relational  
&nbsp;&nbsp;&nbsp;&nbsp;    |-psl  
&nbsp;&nbsp;&nbsp;&nbsp;    |-scripts  

Once the data is downloaded and preprocessed, place a flat csv file called `comments.csv` in the data folder for the appropriate domain: `independent/data/<domain>/`.

If working on a new domain, 3 steps must be taken:

1) Create a new domain directory: `independent/data/<your_domain>/`, and put your flat csv data file called `comments.csv` in that directory.

2) Edit the `independent/scripts/features.py` file to add features for your domain.

3) Edit the `app/config.py` file to add relations to your domain.
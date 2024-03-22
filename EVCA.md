## Command Line Options

***



*  `--help, -h`

   Display help text.


* `-i /--input`

   Input yuv file.

* `-d /--directory`

   Directory to multiple yuv files.

* `-r /--resolution`

   Input resolution [w]x[h]. The default is 1920x1080.

* `-p /--pix_fmt `            

   Input yuv format [yuv420, yuv444]. The default is yuv420.

* `-m /--method`

   Feature extraction method [VCA, EVCA, SITI]. The default is EVCA.
 
* `-t /--transform`

   Transform method [DCT, DWT, DCT_B]. The default is DCT. 

* `-b /--block_size`          

    Set the block size [8, 16, 32]. The default is 32. 

* `-f /--frames`              

   Set the maximum number of frames for feature extraction. The default is 30.

* `-c /--csv`   
              
    Set the name of CSV to write features. Default is ./csv/test.csv

* `-bi/--block_info`  
        
   Write block-level features into a CSV. The default is disabled.

* `-pi/--plot_info`           

   Plot per frame features. Default is disabled

* `-dp/--dpi`                 

   Image quality of the saved output. The default is 100.
 


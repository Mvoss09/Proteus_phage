# Upload data to server

First download all of the data from the shared OneDrive folder and then ```.scp``` to the server.

``` scp -r C:/Users/makha/Downloads/barcode19/b19/* mvoss2@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0331/mvoss2/proteus_phage/barcode18_26 ```
Then move all of these files to a ```raw_data``` folder 
``` mv PAY* mv raw_data18/ ```
Create a list with all of the ```.fastq``` files in it.
```cat barcode18_26/*/*.fastq.gz > phage_barcode18.fastq.gz``` and then check the read count with ```zcat phage_barcode18.fastq.gz | echo $((`wc -l`/4))```. This will check the read count. Do this for both barcoded phage.

Sample dv1-1 is barcode 18 and has  4,674 reads.
Sample dv1d2-2 is barcode 19 and has 174,440 reads.

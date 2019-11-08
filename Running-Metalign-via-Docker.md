## Preliminaries

For the example below, we assume a directory called "/my/directory/" within which Metalign's repo has been installed (according to the wiki page) and your reads file is called "my_reads.fq". In this example, the output file will be /my/directory/metalign_results.tsv.

## The Easy Way

Metalign comes with a wrapper script called metalign.py that runs both stages of the method. The quick usage is:

`docker run --rm -v /my/directory/:/home/workdir/ metalign Metalign/metalign.py /home/workdir/my_reads.fq /home/workdir/Metalign/data/ --output /home/workdir/metalign_results.tsv`

For more sensitive or precise results, you can try running this with the "--sensitive" or "--precise" flags added.

## A quick explanation of the above

As a quick explanation:
* --rm cleans up the container after it has been run
* -v is mounting your local /my/directory/ into the docker container
* "metalign" is the name of the docker image
* we are telling the container to run "metalign.py" within the copy of Metalign stored in the container
* /home/workdir/my_reads.fq are your reads. We prepend /home/workdir/ because this is what the mounted version of /my/directory/ is called within the container
* /home/workdir/Metalign/data/ is a required argument that tells the container where the downloaded database files are
* --output /home/workdir/metalign_results.tsv tells the container where to write the output file. Make sure you prepend /home/workdir/ so it is written within /my/directory/ and not somewhere within the container.


## Running the two steps separately

You can run the two steps of Metalign (pre-filtering the database, then alignment+profiling) separately. One possible use case of this is to retain the pre-filtered database for other uses. Another is if you already have a SAM file and you want to pass this into the alignment+profiling stage (which will then only perform the profiling step). Finally, this allows you to tinker with the parameters more. 

The most simple case will look something like this:

```
docker run --rm -v /my/directory/:/home/workdir/ metalign Metalign/select_db.py /home/workdir/my_reads.fq /home/workdir/Metalign/data/ --db /home/workdir/cmash_db.fna
docker run --rm -v /my/directory/:/home/workdir/ metalign Metalign/map_and_profile.py /home/workdir/my_reads.fq /home/workdir/Metalign/data/ --db /home/workdir/cmash_db.fna --output /home/workdir/metalign_results.tsv
```

There are other options that can be explored, including modulating the filtering parameters for the pre-filtering stage and the profiling stage, normalizing abundances by genome length, and more. You can see them by running one of the following:

```
docker run --rm -v /my/directory/:/home/workdir/ metalign Metalign/metalign.py -h
docker run --rm -v /my/directory/:/home/workdir/ metalign Metalign/select_db.py -h
docker run --rm -v /my/directory/:/home/workdir/ metalign Metalign/map_and_profile.py -h
```
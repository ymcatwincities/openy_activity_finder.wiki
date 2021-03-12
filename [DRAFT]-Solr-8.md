
Solr Docker readme https://github.com/docker-solr/docker-solr/blob/master/README.md

```sh
mkdir solr8
sudo chown 8983:8983 solr8
docker run -v "$PWD/solr8:/var/solr" -p 8984:8983 --name d9_sandbox_rose_custom solr solr-precreate d9_sandbox_rose_custom
#stop docker and remove created container
# unpack solr_8.x_config.zip into data/d9_sandbox_rose_custom/conf/

docker run -v "$PWD/solr8:/var/solr" -p 8984:8983 --name d9_sandbox_rose_custom solr solr-precreate d9_sandbox_rose_custom

```

Configure Open Y to change Solr version to 8.x
Change address port to 8984

Rebuild index information
Reindex 
Check Activity FInder v4 is working now
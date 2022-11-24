* create a multidatacenter seaweedfs cluster that serves as the first class data lake resource for estuary. 
* Data gets uploaded to seaweedfs datalake as soon as a customer sends it to estuary
* we run an augmented instance of seaweedfs that automatically pins to IPFS any files that are stored with it ( likely candidate to fork [go-pebble-ds](https://github.com/ipfs/go-ds-pebble/blob/master/datastore.go) and replace specific code with api calls to our seaweedfs datalake 
* shuttles no longer need to be centralized resources expected to keep track of client data, they would simply retrieve files from the datalake when needed and the seaweedfs datalake cluster would be responsible for pinning data to ipfs
* it may be possible to take advantage of seaweedfs's s3 compatible api to make an s3 compatible api available to our clients 
* monitoring dashboards for seaweedfs will look like this https://github.com/seaweedfs/seaweedfs/wiki/System-Metrics
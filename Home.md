Welcome to the HTest wiki!


Hadoop HBase create instruction - create a table called sourceRecord with one column family - nbk

    create 'sourceRecord', 'nbk' 


We plan on storing 'sourceid', 'timestamp', 'canonical', 'raw' all in the nbk column family

Example code to put data

https://github.com/NathanNeff/hadoop-examples/blob/master/hbase/groovy/loadRandomData/loadRandomData.groovy


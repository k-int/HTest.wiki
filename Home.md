Welcome to the HTest wiki!


Hadoop HBase create instruction - create a table called sourceRecord with one column family - nbk

    create 'sourceRecord', 'nbk' 


We plan on storing 'sourceid', 'timestamp', 'canonical', 'raw' all in the nbk column family


    Result of insert
    => Hbase::Table - sourceRecord
    hbase(main):017:0> scan 'sourceRecord'
    ROW                                                               COLUMN+CELL                                                                                                                                                                                      
     8a3cb622-bba7-4462-bb7c-d764901a3673                             column=nbk:canonical,    timestamp=1467480197316, value=CanonicalRecord                                                                                                                             
     8a3cb622-bba7-4462-bb7c-d764901a3673                             column=nbk:raw, timestamp=1467480197316, value=RawRecord                                                                                                                                         
     8a3cb622-bba7-4462-bb7c-d764901a3673                             column=nbk:sourceid,    timestamp=1467480197316, value=hathitrust                                                                                                                                   
     8a3cb622-bba7-4462-bb7c-d764901a3673                             column=nbk:timestamp, timestamp=1467480197316, value=1467480197178                                                                                                                               
    1 row(s) in 0.0260 seconds




Example code to put data

https://github.com/NathanNeff/hadoop-examples/blob/master/hbase/groovy/loadRandomData/loadRandomData.groovy


Count num rows

    ./hbase org.apache.hadoop.hbase.mapreduce.RowCounter sourceRecord




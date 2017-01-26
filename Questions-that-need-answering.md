1. How are units from EPICS put into Kafka?

    A: They are not yet. There is a ticket on the bitbucket repo for the forwarder to which Dominik is assigned.

2. Which producers and consumers need to work on which platforms and do we have CI set up appropriately?

3. How will we synchronise data across topics? (Start and end of run, need on finer timescale than run?)

4. Will pulse information arrive via EPICS? (proton charge etc through EPICS to Kafka forwarder)

5. Do we need a NeXus file reader?

6. Do any consumers require strict ordering of data? (file writer?)

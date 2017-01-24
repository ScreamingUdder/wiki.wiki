# ISIS Kafka Live Listener

## Features to add
- [NON-FINAL IMPLEMENTATION COMPLETE] Handle sample environment logs in the Kafka Live Listener
  - Receive sample environment data from the EPICS to Kafka forwarder
- [COMPLETE] Add ability to join the stream from the start of the current run
- [LOW PRIORITY] Add ability to join the stream from the start of any run still available on the Kafka cluster

## Changes to Sample Environment Logs

The [ISIS NeXus Streamer](https://github.com/ScreamingUdder/isis_nexus_streamer_for_mantid) sends sample environment logs in messages, however these are currently ignored in the ISIS Kafka Live Listener. Freddie's instrument server does not send sample environment data in Kafka messages, as these data should come from the EPICS to Kafka forwarder it may not be worth him adding such functionality... unless we need to support SECI...

When the listener is started it must be known what sample environment logs will be required. This is so that buffer workspaces and the main accumulated workspace match and can be merged in each update timestep. Possible ways of picking up all sample logs:
- Get this information from the configuration service. Run Afonso's configuration service and instrument server updates configuration at start of run? Or alter the configuration service to pick up details from EPICS PVs, Mantid could then get config through the service's RESTful interface (Poco and Qt have http request support)?
  - This would approximate how it is planned to look at ESS
- Always write all sample environment logs in the first message of the run, SECI updates sample logs at start of run anyway. If a stream is joined later then always go back and get the first sample environment message.
  - Might make sense if we don't want to use a configuration service thing at ISIS
- Remove the requirement for sample logs in timestep workspace and accumulated workspace to match? Maybe configuration service should only be used by the EPICS forwarder and Mantid should just pick up whatever is published to the sample log topic. What are the obstacles to this? Is configuration service needed for other things anyway?

## Connection parameters

Instrument name, to be used as the topic name prefix, is passed as an algorithm property currently. Not a long term solution as the instrument name is already set separately in the GUI so should not have to be entered again by the user. Owen + Mike will work sort this out.

Is any other information required for topic names? Should it be user entered or come from the configuration service?

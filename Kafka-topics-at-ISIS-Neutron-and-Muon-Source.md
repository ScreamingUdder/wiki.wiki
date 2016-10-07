# Naming Convention

This is the naming convention for Apache Kafka topics at ISIS Neutron and Muon Source.

Instrument name in capitals followed by an underscore and the topic description in camelCase. We currently have three topics per instrument: `INSTR_events`, `INSTR_runInfo` and `INSTR_detSpecMap`.

For example: `SANS2D_events`, `SANS2D_runInfo` and `SANS2D_detSpecMap`.

# Topic content

The `_events` topic contains detection events and sample environment data. The `_runInfo` topic contains the topic metadata and the offset of the start of the run in the `_events` topic. The `_detSpecMap` contains the detector-spectrum mapping. `_detSpecMap` and `_runInfo` messages are sent at least once per run, `_events` messages are sent at least once per frame.

Schema for each topic can be found [here](https://github.com/ScreamingUdder/isis_nexus_streamer_schema).

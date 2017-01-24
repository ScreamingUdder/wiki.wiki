We want to deaggregate data into separate topics at ISIS to match ESS where these data will come from different producers rather than a single instrument server. This will allow greater sharing of implementation between ISIS and ESS, for example in the Mantid live listener, and make experience gained in developing and operating the ISIS system more relevant to the ESS.

Proposed plan for changes:
- Put "slow" sample environment data into a separate, single-partition topic. "Slow" here means time-value pair logs, not EPICS waveforms and AreaDetector.

# NeXus file for ESS

NeXus files for ESS should conform to the NeXus standard. This will likely require some change to the standard to support streamed data, including event data and images, and possibly also to support file writing at sufficient rates.

## Changes to NXlog

Incorporates many ideas from Mark Koennecke's proposal for an
`NXstream`.
(https://github.com/nexusformat/NIAC/blob/master/2016/NXStreaming.md).

Allow multidimensional arrays for the value dataset to support other
data such as images.

Add two additional parameters to mark intervals in the data, for example
at each neutron pulse, regular time interval or segment of streamed
data.

`step_time[nSteps]` : time of the step relative to the `start`
attribute of the `time` field

`step_index[nSteps]` : index in the `value` array at the
corresponding `marker_time`

Name to be decided. Suggestions: mark, marker, bookmark, step, segment,
section, slice

Additional attribute of the `time` field to allow it to use the time
difference from the `step_time, `UNIX epoch, or the `start` attribute.
Name to be decided ("`relative_to`*), possible values? (`unix`,
`start`, `step`). Or can the start attribute be a start time integer or
`unix`/`step` string?

With these changes is there any reason to also have `NXevent_data`? Do
the name fields have to match the standard? (then value=detid is not
clear)

Have a step name or type field so that can explicitly be `_ms
timeperiod` or `pulse` etc?

## Timestamps

Integers are preferable as they are easier to work with and compress
better (varint encoding). Should at least allow the use of integers in
the standard.

There should be an attribute for time datasets to define the length of
an integer tick. Mark suggests calling it `time_unit` and specifying in
milliseconds. I also like `tick_length` and would nanoseconds mean we
could use an integer for this? Tobias mentioned this was already
possible somehow?

How to avoid a clash with the current `units` attribute? (`second`,
`microsecond`s, etc)

## Hierarchy

Current hierarchy in ISIS and SNS files:

-   NXentry

    -   NXinstrument

        -   NXsource
        -   NXchopper/NXfilter/NXpositioner (SNS only?)
        -   NXdetector

            -   event datasets

    -   NXcollection (ISIS also use an "IXselog" and "IXrunlog")

        -   NXlog
    -   NXevent\_data

        -   links to event datasets
    -   NXsample
    -   NXmonitor
    -   NXuser

Proposed hierarchy for ESS files:

-   NXentry

    -   NXsource

        -   pulse information
        -   NXlog (with time=pulse times and value=pulse ids?)
    -   NXinstrument

        -   NXchopper/NXfilter/NXpositioner etc

            -   NXlog
        -   NXmonitor
        -   NXdetector

            -   NXevent\_data (or use updated NXlog?)
        -   NXsample

            -   NXenvironment

                -   NXsensor

                    -   NXlog (sample environment logs)

    -   NXuser

ISIS and SNS files have run and experiment metadata loose in NXentry, is
there a better place to put that? Stick it in an NXcollection?
(run\_number, run\_cycle)

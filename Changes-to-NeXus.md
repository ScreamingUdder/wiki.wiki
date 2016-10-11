## New object `NXevent_log`

Depreciate `NXevent_data` and replace with `NXevent_log`. Consistent with `NXlog` but for event data.

Incorporates many ideas from Mark Koennecke's proposal for an
`NXstream`.
(https://github.com/nexusformat/NIAC/blob/master/2016/NXStreaming.md).

Base on `NXlog`.

Allow multidimensional arrays for the value dataset to support other
data such as images.

Add two additional parameters to mark intervals in the data, for example
at a regular time interval or segment of streamed data.

`step_time[nSteps]` : time of the step relative to the `start`
attribute of the `time` field

`step_index[nSteps]` : index in the `value` array at the
corresponding `step_time`

Name to be decided. Suggestions: mark, marker, bookmark, step, segment,
section, slice.

For intervals corresponding to pulses use:

`pulse_time[nPulses]` : time of the step relative to the `start`
attribute of the `time` field

`pulse_index[nPulses]` : index in the `value` array at the
corresponding `pulse_time`

`pulse_time` and `pulse_index` would normally be links to `NXsource`.

Additional attribute of the `time` field to allow it to use the time
difference from the `step_time, `UNIX epoch, or the `start` attribute.
Name to be decided ("`relative_to`*), possible values? (`unix`,
`start`, `step`). Or can the start attribute be a start time integer or
`unix`/`step` string?

Have a step name or type field so that can explicitly be `_ms`, `timeperiod` or `pulse` etc?

## New object for "timestamp-only" data

Choppers will need a 1D dataset of the timestamp for each rotation. They do not need corresponding values and so don't fit nicely in `NXlog` or `NXevent_log`. Single pixels, aka monitors, similarly only require timestamps.

Allowing `value` or `id` dataset in `NXlog` or `NXevent_log` to have a length of 1, would make sense for single pixels, but not for choppers...

## Timestamps

Integers are preferable as they are easier to work with and may be cheaper to compress. We should at least allow the use of integers in the standard.

There should be an attribute for time datasets to define the length of
an integer tick. Mark suggests calling it `time_unit` and specifying in
milliseconds. I also like `tick_length` and would nanoseconds mean we
could use an integer for this? Tobias mentioned this was already
possible somehow?

How to avoid a clash with the current `units` attribute? (`second`,
`microsecond`s, etc)
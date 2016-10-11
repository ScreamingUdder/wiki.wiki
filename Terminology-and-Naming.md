Terminology
-----------

There are a few terms which appear to be used interchangeably. We need
to establish what terminology is being, or will be, used by ESS and
stick to this in NeXus files, flatbuffer schema, our code, etc. Some use
of synonyms and longer, explicit dataset names in NeXus files is due to
HDF4 not supporting different names for links, practically requiring
that every dataset name be unique. This is no longer a problem with
HDF5, we can and should aim for consistent naming.

See also [page on ESS wiki](https://ess-ics.atlassian.net/wiki/display/DMSC/Terminology).

**number - id**

In my opinion if something is used for identification it should always
be an "id", "number" is ambiguous with the total number of *somethings*.
This is mostly, but not always, adhered to in SNS and ISIS files.

**detector bank - detector panel - detector module**

I prefer "bank" to "panel" as I think that "panel" implies a flat array.
However, Morten has been using "panel" so perhaps this is already the
established term.

Detectors in a bank are connected to the same Event Formation Unit (EFU,
terminology from Morten's event formation architecture document).

**pixel id - detector id**

At SNS it is unique to particular detector in the facility. At ISIS it
is only guaranteed to be unique to a detector in the instrument. Affects
choice of 32 or 64 bits.

I prefer "detector id" to "pixel\_id" as it seems to be more common, for
example it is used consistently in Mantid.

**frame - pulse**

Not exactly equivalent, a frame is really the pulse period, but frame id
and pulse id generally mean the same thing, or at least are not both
required. This is complicated at ISIS by the fact that there are two
target stations fed by the same accelerator; some instruments make use
of this and have occasional double length frames where there is a
"missing" pulse.

At ISIS frame number starts at 0 for each run. What about at ESS?
Affects choice of 32 or 64 bits.

Compound word, name format
--------------------------

Most groups and datasets for SNS and ISIS files use lower case,
underscore separated words (snake\_case).
There are some exceptions; SNS have some camelCase (DASlogs,
SNSHistoTool) and ISIS have some without underscore separation
(framelog, runlog, selog). I suggest we stick to snake\_case for ESS as
it is the most common and matches existing NeXus standards.
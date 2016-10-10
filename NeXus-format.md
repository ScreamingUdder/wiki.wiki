# NeXus file for ESS

NeXus files for ESS should conform to the NeXus standard. This will likely require some change to the standard to support streamed data, including event data and images, and possibly also to support file writing at sufficient rates.

[Terminology and Naming](Terminology and Naming)

[Changes to NeXus](Changes to NeXus)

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

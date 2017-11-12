## Writing PEC

Once the PES is written the PEC block is needed. It is the same for all versions, including the colors which use the PECThreads. These are overloaded by a loading routine to reuse the same thread for the same number in Wilcom other software.

This is of a particular concern when two colors could get pigeoned holed to the same PEC-Thread value but are different colors. The machine will use those colors for the readout, but software like Wilcom will use those values as simple thread lookups. So if thread 17 is first, then thread 17 is linked to the first thread described in the header. But, the PEC file itself could give a thread order 17 17 which means that it has a color change from thread color 17 to thread color 17, which registers as a valid color change and might refer to two different threads, both close to thread 17 but, different threads which then get loaded in Wilcom as the same thread.


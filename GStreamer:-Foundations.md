## Elements

An *elements* is the most important class of objects in GStreamer. You will usually create a chain of elements linked together and let data flow through this chain of elements. An element has one specific function, which can be the reading of data from a file, decoding of this data or outputting this data to your sound card (or anything else). By chaining together several such elements, you create a *pipeline* that can do a specific task, for example media playback or capture. GStreamer ships with a large collection of elements by default, make the development of a large variety of media applications possible. If needed, you can also write new elements. That topic is explained in greater detail in the *GStreamer Plugin Writer's Guide*.

## Pads

*Pads* are an element's input and output, where you can connect other elements. They are used to negotiate links and data flow between elements in GStreamer. 
![Revature Logo](https://camo.githubusercontent.com/be446f0bb5d951352c80219182a2e9fd96d4dd9b/68747470733a2f2f6d656469612e676c617373646f6f722e636f6d2f73716c2f313236363134312f72657661747572652d7371756172656c6f676f2d313531383532393133393631382e706e67)

# Overview

The Batches component is a combination of a couple of different components the Batches form, Batches Timeline Filter, and the Batches Timeline. With its purpose set to creating batches and viewing batches by trainer over time.

## Component functionality
### Batches Form
The batches form is used to create new batches see [Batches Service](../Service-API#batch-service). To create a batch the required fields are Curriculum and Start Date. All other fields are optional and can be edited from the batches list below the form. Once created successfully the batch will be added to the batches list which supports the other operations of batch management.

### Batches Timeline Filter
Works closely with the Batches timeline to compile a view that displays the batches by trainer over time. The filter allows for timeline filtering based on Start/End date, Location, Curriculum, Building. Additional options including hiding and showing concluded batches, trainer-less batches, and batches with inactive trainers (see [Trainers](../Trainers)).

### Batches Timeline
This custom chart displays batches by trainer over time. On the chart, one will see 2 major axises (Trainer and Time), Current dateline, Batch blocks, and Grace periods. The two major axises delineate how batches are mapped on the chart. Batch blocks are represented by colored rectangles on the chart, Grace periods are represented as lines between batch blocks. The current dateline marks the current date on the chart and can be dragged to dynamically change the "zoom" level in time.

## Roles capabilities
SVP of technology has read/write permissions on batches. SVP of Technology and Trainer has read access for the other components.
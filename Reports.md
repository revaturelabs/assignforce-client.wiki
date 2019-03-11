![Revature Logo](https://camo.githubusercontent.com/be446f0bb5d951352c80219182a2e9fd96d4dd9b/68747470733a2f2f6d656469612e676c617373646f6f722e636f6d2f73716c2f313236363134312f72657661747572652d7371756172656c6f676f2d313531383532393133393631382e706e67)

# Reports

The reports component of the client application relies on the [Batches Service](../Service-API#batch-service). The reports component compiles a view for 2 charts Outgoing Grads and Incoming Associates. The component supplies an overview for each category respectively for the current year.

## Component functionality
The Reports component will display 2 separate charts that will display calculated values for incoming associates or outgoing graduates. This numbers are derived from the [Settings](../Settings) and the [Batches Service](../Service-API#batch-service)

## Roles capabilities
Both roles have the same capabilities on privileges on this component. Both roles can filter batches according to start dates and download a csv report of the displayed batches.
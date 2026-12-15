# Custom Logs (Streams) Package

Collects log files with a Streams unit that Elastic Agent compiles and runs, instead of an input of the agent.
The package declares the same settings as Custom Logs (a path and a dataset) and adds a line filter. Its template
renders a unit, which the policy carries in its `streams` section. The destination of the unit is the output of the
policy: the package does not name one.

# Python Main

The main functioning of report generation is based on calling different templates (see [Templates](Template) page for more) when we saw the presence of the benchmark's name in JSON reading.

## JSON Reading

The python execution to generate the report reads the JSON file `out.json` and find in `data` part (see [JSON](JSON) page for more) 

## Meta informations

At the beginning of the report, there is few informations about `proc\cpuinfo` like the `meta` part of the JSON file.

## Template calling

The rest of the report is composed of benchmark results.

To generate properly the graphs and the informations about all the benchmarks, it calls a template created manually to insert informations of JSON in the good parts.

To associate results in JSON and python template, there is a mapping in `elements\base.py`.
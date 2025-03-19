# Python report

## Main functionning

The main functioning of report generation is based on calling different templates when we saw the presence of the benchmark's name in JSON reading.

The python execution to generate the report reads the JSON file `out.json` and find in `data` part.

## Report format

This report is genrated in htlm and CSS. After that, this html file is exported in PDF.

## Meta informations

At the beginning of the report, there is few informations about `proc\cpuinfo` like the `meta` part of the JSON file.

## Template calling

The rest of the report is composed of benchmark results. Because of the wide variety of benchmarks available, we need to generate different graphs specific to each one.

To generate properly the graphs and the informations about all the benchmarks, it calls a template created manually to insert informations of JSON in the good parts. To associate results in JSON and python template, there is a mapping in `elements\base.py`.

### Functions

#### to_html(self)

This function is to generate and return in html the part of a specific benchmark.

#### gen_images(self)

Used to generate the benchmark's graphs.

#### get_index(self)

Only used to return the link of benchmark's part for summary.
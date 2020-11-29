Contributing data to [audioBLAST!](https://audioblast.org) is straightforward, and once setup for your data, entirely automated. This document outlines the process to be followed by you and the audioBLAST! team. If this is overwhelming or in any way unclear then you can get in touch by raising a [new issue](https://github.com/audioblast/audioblast.org/issues/new).

## How to contribute
The easiest way to contribute is by providing a regularly updated CSV file with information about your recordings (here is [an example](https://github.com/BioAcoustica/audioblast_ingest) from the [BioAcoustica](http://bio.acousti.ca) project). This file will be read daily by the audioBLAST ingest system. Once this file is online you can raise a [new issue](https://github.com/audioblast/audioblast.org/issues/new) for us to review the file.

### File analysis
One of the core features of the audioBLAST system is the analysis functionality. In order for the analysis system to process your files they must be available online with URLs specified in the ingest file. If your files are not available online then these analyses can be run locally by you and the results ingested via CSV files. 

### What do the audioBLAST team need to do?
1. Verify that the supplied file is correct
2. Create a module in [api.audioblast.org](https://github.com/audioblast/api.audioblast.org) to expose the supplied file to the ingest system
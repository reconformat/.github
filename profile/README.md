# recon: simulation results for networks and the web

**recon** is a pair of small, open file formats for simulation results: time series, parameters
and metadata. Both are built on [msgpack](https://msgpack.org).

- **wall** (`.wll`) is for **writing**. It is an append-only journal that a simulation writes rows
  to as it runs. Another program can read the file while it is still being written, and a file
  cut short by a crash still reads up to its last complete entry.
- **meld** (`.mld`) is for **reading**. Each signal is stored in one place, and the header gives
  its location, so a program can fetch one signal from a large file without reading the rest. It
  can do this over HTTP too, with one `Range` request. Signals can be compressed (gzip).

A wall converts to a meld in one pass. Both formats hold:

- several tables per file, each with its own time base;
- objects (nested values, for parameters and settings);
- metadata at file, table and variable level (units, descriptions, anything else);
- aliases: a signal stored once, read under another name, negated or scaled with an offset.

The format is defined in [recon-spec](https://github.com/reconformat/recon-spec). Every
implementation is tested against the same conformance fixtures, and a read/write matrix checks
that each one reads the files the others write.

## Implementations

| Language / platform | Repository | Read | Write | Over HTTP | Converters | Status |
|---|---|---|---|---|---|---|
| Python (reference) | [pyrecon](https://github.com/reconformat/pyrecon) | wall, meld | wall, meld | yes | dsres `.mat`, CSV in and out, wall to meld; `recon` command line | modernised, release in preparation |
| Java | [jrecon](https://github.com/reconformat/jrecon) | wall, meld | wall, meld | yes | CSV, wall to meld | modernised, release in preparation |
| C | [crecon](https://github.com/reconformat/crecon) | wall, meld | wall, meld | (via your I/O callbacks) | wall to meld; `recon-dump`, `recon-wall2meld` | [2.2.0 released](https://github.com/reconformat/crecon/releases/tag/v2.2.0) (GitHub release, vcpkg overlay port) |
| TypeScript (browsers and Node) | [tsrecon](https://github.com/reconformat/tsrecon) | wall, meld | wall, meld | yes | wall to meld; [demo viewer](https://reconformat.github.io/tsrecon/) | release in preparation |
| MATLAB and Simulink | [mrecon](https://github.com/reconformat/mrecon) | wall, meld | wall, meld | yes | `SimulationOutput`, `Dataset`, logged signals, `timeseries`, `timetable`, `.mat` files | [1.0.0 released](https://github.com/reconformat/mrecon/releases/tag/v1.0.0) (toolbox `.mltbx`) |
| GNU Octave | [mrecon](https://github.com/reconformat/mrecon) | wall, meld | wall, meld | yes | structs, matrices, `.mat` files | [1.0.0 released](https://github.com/reconformat/mrecon/releases/tag/v1.0.0) (Octave package) |
| Julia | [ReconFormat.jl](https://github.com/reconformat/ReconFormat.jl) | wall, meld | wall, meld | yes | Tables.jl (DataFrames, CSV.jl, Arrow.jl, ...) both ways | 0.1.0 release in preparation ([docs](https://reconformat.github.io/ReconFormat.jl/)) |
| Julia: SciML / ModelingToolkit and Dyad | [ReconFormat.jl](https://github.com/reconformat/ReconFormat.jl) | | | | solutions to recon with names, units and parameters, and back | 0.1.0 release in preparation |
| C# / .NET (.NET Framework 4.8, .NET 8 and later; compatible with Aras Innovator) | [csrecon](https://github.com/reconformat/csrecon) | wall, meld | wall, meld | yes | wall to meld; `recon-dump`, `recon-write` | in development |

All of them are MIT licensed. Their dependencies are small. MATLAB, Octave and TypeScript need
nothing beyond the platform itself. Python, Java and Julia use a few common packages: msgpack in
Python and Java, and compression codecs. C needs msgpack-c and zlib, which its build fetches if
they are missing.

## Simulation tools

recon is not tied to any one tool. Results get into recon in three ways:

1. **Converting a tool's results files.** Most Modelica and FMI tools write Dymola's `dsres`
   format (MATLAB v4 `.mat`) or CSV, and pyrecon converts both.
2. **Converting results in memory.** The MATLAB and Julia implementations convert their
   platform's result objects directly.
3. **Writing recon from a simulator.** A tool can write a wall as it runs, using any
   implementation.

| Tool | Writes | Into recon |
|---|---|---|
| [Dymola](https://www.3ds.com/products/catia/dymola) | dsres `.mat` | `recon dsres2meld` (pyrecon) |
| [CATIA Systems](https://www.3ds.com/products/catia) | dsres `.mat` | `recon dsres2meld` |
| [OpenModelica](https://openmodelica.org) | dsres `.mat`, CSV | `recon dsres2meld`, `recon csv2meld` |
| [OMSimulator](https://github.com/OpenModelica/OMSimulator) | dsres `.mat`, CSV | `recon dsres2meld`, `recon csv2meld` |
| [Modelon Impact](https://modelon.com/modelon-impact/) | dsres `.mat` | `recon dsres2meld` |
| JModelica.org | dsres `.mat` | `recon dsres2meld` |
| [PyFMI](https://github.com/modelon-community/PyFMI) | dsres `.mat` | `recon dsres2meld` |
| [FMPy](https://github.com/CATIA-Systems/FMPy) | CSV | `recon csv2meld` (pyrecon), or jrecon's CSV converter |
| [MATLAB](https://www.mathworks.com/products/matlab.html) and [Simulink](https://www.mathworks.com/products/simulink.html) | workspace data, `.mat` | `recon.save` (mrecon) |
| [GNU Octave](https://octave.org) | workspace data, `.mat` | `recon.save` (mrecon) |
| Julia [SciML](https://sciml.ai) / [ModelingToolkit](https://github.com/SciML/ModelingToolkit.jl) | `ODESolution` and other solutions | `writerecon` (ReconFormat.jl) |
| [Dyad](https://help.juliahub.com/dyad/v3/) | analysis results (ModelingToolkit underneath) | `writerecon` (ReconFormat.jl) |

Any other tool that exports CSV can be converted the same way.

## How recon compares

recon is meant for exchanging simulation results. It is not a query engine or a general array
store. It aims to be simple enough to implement completely in any language (the specification is
a few pages long), to suit simulation results, and to work over a network. Here is how it compares
with formats that are often used for the same job:

| | recon | CSV | MATLAB v4 `.mat` (dsres) | HDF5 | Apache Arrow (IPC / Feather) | DuckDB |
|---|---|---|---|---|---|---|
| What it is | two simulation-results file formats | text table | binary matrices, plus a naming convention for results | general hierarchical array store | columnar data format | embedded analytical database |
| Written while the simulation runs, readable meanwhile | **yes** (wall) | yes | some tools write it incrementally | yes, with care (SWMR mode for concurrent readers) | streaming format appends record batches | yes (transactions) |
| Survives a crash mid-write | **yes**: reads up to the last complete entry | mostly (last line may be partial) | depends on the writer | the file can be corrupted | complete batches can be read (streaming format) | yes |
| Read one signal without reading the rest | **yes** (meld) | no: the whole file is parsed | no: values are interleaved by time point | yes (chunked datasets) | yes (file format) | yes |
| Fetch one signal over plain HTTP | **yes**: one `Range` request after the header | no | no | needs special drivers or services | possible (footer, then buffers) | read-only over HTTP(S), via an extension |
| Several tables / time bases per file | **yes** | no | two matrices: constants and one time base | yes | one schema per file | yes |
| Parameters and nested settings | **yes** (objects) | no | constants only | yes (groups, attributes) | no | yes (tables, JSON) |
| Units and descriptions | **yes**, in variable metadata | only by convention, in headers | in description text, by convention | attributes, no standard names | string key/value metadata | column comments |
| Aliases (negated / scaled signals stored once) | **yes** | no | yes (sign only) | no | no | views |
| Compression | gzip per signal, with byte shuffling for floats | whole file only | none | yes, many filters | LZ4, Zstandard | built in |
| Exact numbers | float64, float32, 64-bit integers, booleans, strings | depends on how numbers are printed | float64 / float32 | yes | yes | yes |
| What an implementation needs | msgpack (one small library, or none) | nothing | a few hundred lines | libhdf5, a large C library | Arrow library | the DuckDB engine |
| In a web browser | **yes** (tsrecon) | yes | rarely | via WebAssembly builds | yes (Arrow JS) | yes (DuckDB-Wasm) |
| Human-readable | no (`recon dump` prints JSON) | **yes** | no | no | no | no (SQL) |
| A standard layout for simulation results | **yes**: that is what it is for | no | the dsres convention | no: each tool defines its own | no | no |
| Analytics ecosystem | small | universal | MATLAB, Python, Modelica tools | large, scientific | very large | SQL over everything |

The formats work well together:

- **CSV** remains the lowest common denominator. pyrecon and jrecon convert in both directions.
- **dsres `.mat`** is the de facto output of Modelica and FMI tools. Converting it to a meld adds
  random access, HTTP access, compression and proper metadata. Aliases are kept.
- **HDF5** fits large array data and tools that already build on it. recon covers simulation
  results specifically, with a far smaller implementation.
- **Arrow and DuckDB** are where analysis happens. A recon table is a column table, so
  ReconFormat.jl's Tables.jl interface, pyrecon's NumPy output and tsrecon's typed arrays feed
  them directly. Store and exchange results as recon, and load them into Arrow or DuckDB to query
  many runs at once.

## History

The formats were designed by Michael Tiller and Peter Harman and presented at the
Modelica Conference 2014. In 2026 they were clarified,
given conformance fixtures, extended with gzip compression, and implemented in TypeScript,
MATLAB/Octave and Julia alongside the original Python, Java and C.

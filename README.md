# An Interactive Textbook in Applied Statistics

**Interactive textbook built with Pluto.jl · Part 1 — Chapter 1: Experimental Data, Error Analysis and Visualization**

This repository contains an interactive statistics textbook written in [Julia](https://julialang.org/) and [Pluto.jl](https://plutojl.org/).
The sliders inside the notebook change physical quantities directly, and the plots and conclusions are recomputed in real time — readers do not need to read any code.

## How to open it

### 1. Run in the browser (no installation)

Click the Binder link below, wait for the environment to build, then open `part1.jl`:

https://mybinder.org/v2/gh/ouyang-sword/pluto--an-Interactive-Textbook-in-Applied-Statistics/HEAD?urlpath=pluto

> The first build has to install the Julia packages and takes about 3–8 minutes; reopening inside the same Binder session is fast.

### 2. Open with Pluto on your own machine (recommended)

```julia
using Pkg
Pkg.add("Pluto")
using Pluto
Pluto.run()
```

Paste this into the **Open a notebook** box on the Pluto home page:

```
https://raw.githubusercontent.com/ouyang-sword/pluto--an-Interactive-Textbook-in-Applied-Statistics/main/part1.jl
```

### 3. Clone and run locally

```bash
git clone https://github.com/ouyang-sword/pluto--an-Interactive-Textbook-in-Applied-Statistics.git
cd pluto--an-Interactive-Textbook-in-Applied-Statistics
julia --project=. -e 'using Pluto; Pluto.run()'
```

`Project.toml` declares the dependencies, so Pluto installs `Plots`, `PlutoUI` and `Measurements` automatically when the notebook is opened.

## Files

| File | Contents |
|---|---|
| `part1.jl` | The Pluto notebook itself (Chapter 1) |
| `Project.toml` | Dependency declarations, so everyone gets the same environment |
| `index.html` | Project landing page (published with GitHub Pages) |
| `binder/start` | Binder start script, serving the notebook with Pluto |

## Chapter contents

- Types of data in physics experiments: categorical / numerical, discrete / continuous
- Standard notation for measured values and uncertainties; sources and classification of errors
- Basic rules of error propagation and the partial-derivative method
- Simple-pendulum case study: how length and period measurements affect the estimate of g
- Interactive visualization: drag the sliders and watch the error bands change in real time

## License

The textbook content is intended for teaching purposes. If you cite or adapt it, please credit the source.

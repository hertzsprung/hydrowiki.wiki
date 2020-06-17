https://parallel-in-time.org

Classification of [Burrage 1997](https://doi.org/10.1023/A:1018997130884):
* parallelization across the steps: solving multiple time steps concurrently on different processing units, e.g. Parallel Full Approximation Scheme in Space and Time (PFASST) ([Emmett and Minion, 2012](https://doi.org/10.2140/camcos.2012.7.105))
* parallelization across the method: intermediate stage values are computed in parallel, e.g. [Butcher 1997](https://doi.org/10.1023/A:1018934516771)
* parallelization across the problem: full problem is split into subproblems coupled iteratively
* also, exponential integration methods [Schreiber et al., 2017](https://doi.org/10.1177/1094342016687625) -- integrate one time step at a time, summing solutions of fully decoupled systems solved in parallel

# 🌿 quilt-julia

> **Quilt as a multiple-dispatch system.** Julia was built on a bet: that the right way to write scientific code is to dispatch on the *types* of the arguments, not on the names of the functions. When you express the Quilt cell model in Julia, the cell kinds *become* the dispatch types. The reactive engine is not a runtime thing you walk — it is a type lattice the language already knows how to walk.

> **Status:** this repo is a design essay. There is no Julia code here yet, only the sketches below, and they have not been compiled or run.

<p align="center">
  <img src="assets/splash.png" alt="quilt-julia: the reactive engine is a type system" width="800">
</p>

<p align="center">
  <a href="#why-this-exists">Why</a> •
  <a href="#the-philosophy">Philosophy</a> •
  <a href="#what-works-crazy-well">What works</a> •
  <a href="#what-needs-crazy-workarounds">Workarounds</a> •
  <a href="#deeper-understanding">Deeper understanding</a>
</p>

[![license](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)
[![julia](https://img.shields.io/badge/language-Julia-purple.svg)](https://julialang.org)
[![dispatch](https://img.shields.io/badge/multiple--dispatch-native-blueviolet.svg)](#)

---

## ✦ Why this exists

Most reactive engines are graphs: a node per cell, an edge per dependency, a walker that follows the edges when a value changes. The graph is in the runtime. The data is in the runtime. The walk is in the runtime.

Julia was built by people who said: *what if the graph were the type system?* When you call `f(x, y)`, Julia picks the implementation of `f` based on the *types* of `x` and `y`, not on the name of `f`. This is multiple dispatch. It is the soul of the language.

Quilt in Julia is the version where cell kinds are abstract types, cell implementations are concrete types, and formula evaluation is a dispatch problem. You change a `ValueCell{Int}` from `3` to `4`, and Julia knows which `FormulaCell`s depend on it — because the dependency is encoded in the *type signature* of the formula.

This repo is the design for a polyformalism port of Quilt to Julia. The same model, expressed in the language that wanted the type system to be the runtime, and got it.

## ✦ The philosophy

The Quilt model is language-independent. A cell is a typed unit of state. A formula is a function over dependencies. A listener is a callback. A sheet is a graph. The polyformalism question is: *what does the model look like when the language's central feature is multiple dispatch?*

The Julia version emphasizes:

- **Cell kinds as abstract types.** `AbstractCell` is the root. `ValueCell`, `FormulaCell`, `ListenerCell` are subtypes. New cell kinds are new types.
- **Formulas as methods, dispatched on cell types.** `evaluate(::FormulaCell, ctx) = ...` is a method. The reactive engine is the dispatch.
- **Dependencies as type parameters.** `FormulaCell{:savings, Tuple{:income, :expenses}}` declares its dependencies in the type. Julia's compiler can specialize on this.
- **The reactive engine is not a graph walk — it is a `Broadcast` over types.** When a value changes, you `Broadcast` an update over all `FormulaCell` types that have the changed value in their dependency tuple. The compiler knows which.
- **The scientific community already uses this pattern.** DifferentialEquations.jl, ModelingToolkit.jl, and JuMP all use multiple dispatch to express "this equation, with these variable types." Quilt is the same pattern, for reactive cells.

The polyformalism insight: **in Julia, the reactive engine is not a thing you write. It is a thing the type system already does.** Multiple dispatch *is* reactive evaluation. The cell kind lattice *is* the dependency graph. The runtime walk is a type-driven call.

## ✦ What works crazy well

### 1. Cell kinds are types

In Julia, you don't write `kind: "value"` and then check it. You write a type, and dispatch does the check for you.

```julia
abstract type AbstractCell end

struct ValueCell{T} <: AbstractCell
    path::Symbol
    value::T
end

struct FormulaCell{Name, Deps, T} <: AbstractCell
    path::Symbol
    compute::Function  # fn(ctx) -> T
    deps::Deps
end

struct ListenerCell <: AbstractCell
    path::Symbol
    listen::Symbol
    callback::Function
end
```

`ValueCell{Int}` and `ValueCell{String}` are different types. The compiler will not confuse them. The reactive engine doesn't have to check the `kind` field — it dispatches on the type.

**Polyformalism insight:** in TypeScript, the cell kind is a string discriminator. In Julia, it is a type. The shape is the same, but the latter is checked by the compiler. The cost of type discipline is paid once, by the author; the benefit is paid forever, by the runtime.

### 2. Formulas are methods on the cell type

A formula in Julia is not a function stored in a struct field (though you can do that). It is a *method* dispatched on the cell's type. The reactive engine is the dispatch.

```julia
# The formula is the dispatch
evaluate(c::ValueCell, ctx) = c.value
evaluate(c::FormulaCell{:savings}, ctx) = ctx[:income] - ctx[:expenses]
evaluate(c::FormulaCell{:rate}, ctx) = ctx[:savings] / ctx[:income]
evaluate(c::ListenerCell, ctx) = c.callback(ctx)
```

When the engine encounters a `FormulaCell{:savings}`, Julia dispatches to the savings formula. The engine doesn't know about formulas — it just calls `evaluate(cell, ctx)`, and the type system does the rest.

**Polyformalism insight:** in a dynamic language, the reactive engine is a switch on `kind`. In Julia, it is a dispatch. The first is a runtime thing; the second is a compile-time thing. Same behavior, different cost.

### 3. Dependencies as type parameters

The dependency list is part of the type. The compiler can ask, at compile time, *which formulas depend on a given input?*

```julia
# Type-stable dependency query
dependencies(::Type{FormulaCell{Name, Deps}}) where {Name, Deps} = Deps
dependencies(FormulaCell{:savings, Tuple{:income, :expenses}})  # (:income, :expenses)
```

When the user changes `income`, the engine asks: which `FormulaCell` types have `:income` in their `Deps` parameter? It recompiles a list, then dispatches to each. The list is built by type query, not by graph walk.

**Polyformalism insight:** the dependency graph in a reactive engine is a runtime data structure. In Julia, it is a *type relation*. The compiler can answer "which formulas depend on X?" in O(1), by type parameter query, instead of O(N) graph walk.

### 4. Broadcasting is the reactive loop

Julia's `Broadcast` is a parallelizable, type-stable way to apply a function to every element of an array. Quilt's reactive loop is `Broadcast` over the sheet's cells.

```julia
function update!(sheet, changed::Symbol)
    # Find all formulas that depend on the changed cell
    affected = filter(c -> changed in dependencies(typeof(c)), sheet.cells)
    # Broadcast evaluate over the affected cells
    results = broadcast(c -> evaluate(c, current_context(sheet)), affected)
    # Update the sheet with the new values
    foreach((c, r) -> set_value!(sheet, c.path, r), affected, results)
end
```

The `broadcast` is type-stable. The compiler can fuse it, vectorize it, parallelize it. The reactive loop is a tight, vectorizable expression.

**Polyformalism insight:** Julia's `Broadcast` was designed for array computing, not for reactive engines. But the shape is the same. The polyformalism insight: *many patterns in scientific computing are the cell model in disguise*. Quilt makes the disguise visible.

### 5. ModelingToolkit is Quilt for differential equations

ModelingToolkit.jl is a Julia library for symbolic-numeric hybrid computing. You write a system of equations; it generates efficient code. The system is a graph of variables with dependencies. The variables can be "inputs" or "computed." The dependencies are explicit.

**This is Quilt.** The cell kind is a `ModelingToolkit.Variable`. The formula is a `ModelingToolkit.Equation`. The sheet is a `ModelingToolkit.System`. The reactive engine is the compiler.

**Polyformalism insight:** the cell model is the same as the equation model. Variables have values. Equations relate variables. The reactive engine is the solver. Quilt is to data what ModelingToolkit is to physics — the same shape, different domain.

## ✦ What needs crazy workarounds

### 1. No first-class sheets

Julia doesn't have a "sheet" type. You build one with arrays, dicts, or DataFrames. There is no built-in notion of "a collection of cells with reactive edges."

**Workaround:** Use a `Dict{Symbol, AbstractCell}` as the sheet, with a separate `Dict{Symbol, Vector{Symbol}}` for the dependency map. The polyformalism insight: *the sheet is a runtime data structure, not a language primitive*. Julia doesn't have it, so you build it.

**Insight gained:** the sheet in Quilt is not a language feature. It is a *data structure* in whatever language you're using. Some languages (Pydantic, Mojo) make it a type. Others (Julia, C, C++) make it a struct or a dict. The model is the same.

### 2. Type stability and dynamic dependencies

Type parameters in Julia must be `isbits` (concretely representable in memory). A `Tuple{:income, :expenses}` is fine. A list of dependencies built at runtime is not. The dynamic-deps case requires `Vector{Symbol}` instead of `Tuple`, which loses type stability.

**Workaround:** When dependencies are dynamic, use `Vector{Symbol}`. The compiler can still specialize on the cell's kind, just not on its dependencies. The reactive engine walks the vector at runtime.

**Insight gained:** the static-vs-dynamic dependency distinction is a real performance boundary. In Julia, you feel it. In other languages, it is hidden. Making it visible is a feature.

### 3. Async is awkward

Julia has `Task` and `Channel`, but they don't compose with multiple dispatch the way async/await does in C# or Swift. A Quilt `api` cell (one that fetches from a URL) is awkward to express.

**Workaround:** Use `Threads.@spawn` for parallel work, or write the async part as a callback that updates the cell when done. The reactive engine is a single thread by default, but you can parallelize the formula evaluation.

**Insight gained:** Julia's concurrency model is *task-based*, not *promise-based*. The reactive engine is more naturally a task graph (a DAG of computations) than a promise graph. The polyformalism insight: *the reactive engine is a DAG evaluator, not an async runtime*.

### 4. The compile latency

Julia's JIT compiles the first time a method is called. A Quilt sheet with 1000 cells will trigger 1000 compilations on the first run. This is the "time to first plot" problem, and it is real.

**Workaround:** Use `PrecompileTools` to precompile the common dispatches. Or use PackageCompiler to build a binary. Or just accept the latency — for interactive scientific work, it's a feature, not a bug.

**Insight gained:** Julia is fast when warm, slow when cold. The cell model is the same in any language, but Julia's compilation model makes the *first run* visibly expensive. This is a useful reminder: the cell model is a *graph*, and a graph is a *compilation unit*.

## ✦ Deeper understanding

From thinking Quilt through in Julia, the following insights emerge:

1. **The reactive engine is a type system.** Multiple dispatch is the reactive engine. The cell kind lattice is the dependency graph. Type parameters carry the dependencies. The compile-time cost is amortized over a million evaluations. The polyformalism insight: *the reactive engine is not a thing the language lacks; it is a thing the language already does*.

2. **The cell model is the equation model.** A `ValueCell` is a variable. A `FormulaCell` is an equation. A `ListenerCell` is an observer. The reactive engine is a solver. The polyformalism insight: *Quilt is the equation solver for general reactive systems*. Differential equations are one domain. Reactive cells are another. The model is the same.

3. **Dispatch is a switch, and a switch is a graph walk.** In TypeScript, the reactive engine is a `switch(kind)`. In Julia, the reactive engine is a dispatch. In C, it's a function pointer in a struct. In SQL, it's a JOIN. The polyformalism insight: *the shape of the engine is the same in every language; only the syntax changes*.

4. **Julia is the language of the working scientist.** Python is the language of the beginner. C is the language of the kernel. Julia is the language of the person who needs to *do science* and isn't willing to wait for Python or pay the C tax. Quilt in Julia is the working scientist's notebook — and the polyformalism insight: *Quilt is a notebook, not a framework*.

5. **Type stability is the cost of the reactive engine.** A reactive engine that dispatches on `kind` strings is type-unstable. A reactive engine that dispatches on cell types is type-stable. The polyformalism insight: *in Julia, you can pay the type-stability cost up front, and the runtime is fast forever*.

6. **The "graph" in a reactive engine is a partially ordered set.** The formulas form a partial order: savings comes after income and expenses. The reactive engine topologically sorts the cells. The polyformalism insight: *a cell graph is a poset, and Julia's type system is a poset, and the match is not an accident*.

## ✦ Real-world scenarios

**🔬 Scientific notebook** — A biologist has 100 measurements and 20 derived quantities. The Quilt sheet is the notebook. Formulas are typed by their dependencies. The reactive engine recomputes when a measurement changes. The biologist writes math, not glue.

**🧪 Symbolic regression** — A chemist wants to find a formula that fits their data. The Quilt sheet holds the candidate formulas as `FormulaCell`s. The reactive engine evaluates all of them in parallel. Julia's multiple dispatch makes the evaluation type-stable. The polyformalism insight: *Quilt in Julia is symbolic regression, with the cell model as the search space*.

**📈 Real-time data pipeline** — A financial analyst has a stream of market data. The Quilt sheet computes derived signals. When a price changes, only the dependent signals recompute. Julia's `Broadcast` makes the recompute fast. The polyformalism insight: *the cell model is a dataflow graph, and dataflow graphs are parallel, and parallel is what Julia is for*.

**🤖 LLM agent state** — An LLM agent's working memory is a sheet. The user message is a `ValueCell`. The tool calls are `FormulaCell`s. The next prompt is a `FormulaCell` over the tool results. The reactive engine updates the sheet after each LLM response. Julia's dispatch makes the agent's state type-checked. The polyformalism insight: *an agent's state is a sheet, and Julia's type system is the agent's contract with itself*.

## ✦ How it fits in the ecosystem

`quilt-julia` is the **scientific computing layer** of the Quilt polyformalism stack. The full set of 12 languages:

| Language | What it reveals | What needs workarounds |
|---|---|---|
| TypeScript (canonical) | Reactive evaluation is natural | Hides the state machine structure |
| **Tutor (1970)** | Multi-user cells are the default | No closures, no async, no nested data |
| **Pydantic-AI (Python)** | Type safety is the runtime contract | Async overhead, slow interpreter |
| **Mojo** | Cells are types, not values | Young language, moving target |
| **Julia (this)** | The reactive engine is a type system | No first-class sheets, compile latency |
| Chapel | Distributed cell evaluation | Verbose syntax |
| COBOL | Hierarchical cells map to divisions | No closures |
| C | The mathematical core | No reactivity, just procedure calls |
| C++ | Type-erased cell kinds | Templates explode |
| C# | The enterprise-friendly version | Heavy runtime |
| Metal | GPU-evaluated cells | Host-device split |
| Swift | Actors = cell isolation | Verbose for simple sheets |

The Julia version is for the *working scientist* — the person who needs to compute, not the person who needs to ship a product. The cell model is the same; the audience is different.

## ✦ Why you should care

If you've ever wanted a reactive engine that is also a type system. If you've ever wanted the cell kind to be a type, not a string. If you've ever wanted the dependency graph to be a type parameter, not a runtime data structure. If you've ever wanted to write a Quilt sheet the way you write a differential equation — in the language where that *is* the way you write.

This is for you.

Julia is the language that says: the runtime is not the place for the type system. The runtime is the place for *values*. The cell model is a system of types, and Julia is a language built for systems of types.

For Quilt code that runs today, see [quilt](https://github.com/SuperInstance/quilt).

## ✦ License

Apache 2.0. See [LICENSE](./LICENSE).

---

**Multiple dispatch is the reactive engine. The cell kind lattice is the dependency graph. Julia has been the cell model all along.**

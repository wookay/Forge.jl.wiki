```julia
using Clang.wrap_c
push!(Libdl.DL_LOAD_PATH, joinpath(Pkg.dir("Cxx"), "deps/build/clang-3.7.1/lib"))
context = wrap_c.init(; output_file="wrap.jl", header_library=x->"libforge", common_file="libforge_h.jl", clang_diagnostics=true)
context.options.wrap_structs = true
wrap_c.wrap_c_headers(context, ["/Users/wookyoung/ipap/epic/forge/include/forge.h"])
```
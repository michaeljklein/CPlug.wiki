## Welcome to the CPlug wiki!

CPlug is a Haskell library to add the following feature to a Haskell + C project:
* Recompile a `foreign` C function after partial application

This is effectively a JIT.

### Goals achieved:
* Be able to apply arguments to `Recompilable` functions in any order and maintain the ability to recompile
* Be able to strip "pure" C function from Compilable version

### Goals:
* Generate a Haskell Module from a .c file (being done with `language-c`)
* Automatically generate `HaskellCType a -> CTypeString` functions (should probably double-check, but `Data.Text.Lazy.Builder.Int` could probably cover almost everything. (mostly done))
* Have imported functions be recompilable
* Be able to mark C functions as safe/unsafe within the .c file
* Have a natural interface to use the Compilable C functions within Haskell (almost there..)
* Be type safe*, if compilation fails, return original function (which will always exist since a version will have to compile for the module to compile)
* Utilize carray
* Be fast

### Antigoals:
* Be able to extract single functions from a .c file
* Optimize C or Haskell code (not including what GHC/GCC/Clang does)
* Parse anything other than declarations
* Generate C code with different syntax on the fly (including `#define`s)
* Modify the types of the Haskell module functions (except for application/extraction)
* Get too fancy with compilation options (actually, considering a CompilationOptions datatype that would cover this, but still push any non-default configuration to the user)
* Use TemplateHaskell
* Worry about structs (there's a GHC feature request that could cover this, but it's not going to be soon)
* Detect most common arguments (based on last N in stream) and automatically recompile (unless can be stuck together easily towards 1.0) 

### Possible Goals:
* Allow the passing/accepting of (limited) Haskell types to the C functions
* Be able to pull used functions from headers and drop rest 
* By the time this is finished, there could be enough interface to generate SWIG bindings without too much trouble so, when the time comes, I'll look into that.
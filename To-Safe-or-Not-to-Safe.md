At the time of this writing, I just pushed a commit that adds the following:
* A possibly unsafe `isUndefined` function, to check if a value is `Prelude.undefined`
* `Resolvable` and `Compilable` classes that utilize `isUndefined`

To understand what this means, consider a simple example `Compilable` function that uses `Fixable`:

    sum3 :: Fix Int -> Fix Int -> Fix Int -> Wrapped (Int -> Int -> Int -> Int) Int
    sum3 x y z = Wrap (\a b c -> a + b + c) (unFix x + unFix y + unFix z)
      where
        unFix Unfixed = 0
        unfix (Fixed x) = x

We want to be able to do the following with `sum3`:

1. `sum3 1 2 3 == 6`
2. `sum2with1 = compile $ sum3 1` (`sum2with1 === \y z -> 1 + y + z`)


But with the above definition and `Compilable` defined with `Fix`, we can only get:

1. `sum3 (Fixed 1) (Fixed 2) (Fixed 3) == Wrap (\a b c -> a + b + c) (Fixed 6)`


I've found three ways to improve this:

1. Make `Wrapped` an instance of `Functor`, and a few other classes
2. Instead of checking whether a parameter is `Fixed` or `Unfixed`, just check if it's `Prelude.undefined`
3. Define a `Compilable` specific application operator `$$`


This allows you to have things like:
    
    sum3 :: Int -> Int -> Int -> Wrapped (Int -> Int -> Int -> Int) Int
    sum3 $$ 1 $$ 2 $$ 3 == Wrap 6 6
    unwrap $ Wrap 6 6 == 6
    fmap (+1) Wrap 6 6 == Wrap 6 7


So you might be thinking: "This is cool, why have anything else?" or you might be thinking "How dare you use unsafe things and weaken the type system!" so here's some pros/cons then Q/A:

Without `Fix`:
Pros:
* Cleaner interface, types, and syntax for the library user
Cons:
* More going on in the background (type, etc. wise)
* Could be _slightly_ slower, but should be optimized away as it's all known at compile time
* Uses `makeStableName`, which is experimental
* Uses `unsafePerformIO` with `makeStableName`
* A single `isUndefined` check takes about four times as long (still only ~32.16 ns, on my computer)

With `Fix`:
Pros:
* Type safer
* `IO` safer
* A bit faster (comparable with overhead of applying `id`)
Cons:
* Much more of a pain to use
* Library user will likely never need to type `Unfixed` and so **every** argument to a `Compilable` function will have to be annotated

Q: Wait a second, dropping `Fix` means using `unsafePerformIO`? Why even consider that?
A: While I'm not sure (and if it is true, it may not remain so, as `makeStableName` is experimental in GHC), it seems that `makeStableName` is completely safe for global constants. As it works for `undefined`, as far as I can tell, it grabs the reference to `undefined`, and as `undefined` is a global constant, its reference should never change. `unsafePerformIO` is _only_ used to grab the stable name of `undefined` and another object, so that they can be compared. I have some tests ready to add to the repo, so it should work.

Q: But using `undefined` weakens the type system. Why is this acceptable?
A: Really, in general, it's not. There are a few reasons why it's ok here:
1. `undefined` is never being returned from a function
2. `undefined` is not being used for errors (so not being introduced to make partial functions)
3. The library user should never need to pass `undefined` to a function
4. `undefined` is being used as a placeholder, not a default/error value or anything other than: "Hey GHC, I've passed enough arguments for you to return the `Wrapper` at the end...so can I haz it? Oh, and if you could let me know which ones I passed before asking, that would be great."


The current 'solution' is to keep both. The methods that use `undefined` will be the standard ones (`Compilable`, `Resolvable`, `compile`, etc.) and the others will have "fix" in their names (`FixCompilable`, `FixResolvable`, `fixCompile`, etc.).
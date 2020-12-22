[[_TOC_]]

To add a new index calculation to the epic software the following two steps must be done:

1. implement a new power index class
1. integrate the new class


# create new index

After thought of a name for the new index implementation (we use "NewIndex" for this tutorial) the new files `include/index/NewIndex.h` and `src/index/NewIndex.cpp` must be created.

For the implementation of the new class there are two options. The first (and simpler) option "independent implementation" is to create all functionality needed (independent from other power index implementations) from the scratch up while the second option "derived implementation" is to use already implemented functionality from the existing indices.


## independent implementation

For creating a completely new power index implementation the `include/index/ItfPowerIndex.h` interface must get implemented (i.e. inherit from ItfPowerIndex and implement the pure virtual methods). For a description what the pure virtual methods are supposed to do, see the comments in the `include/index/ItfPowerIndex.h file`.

What must be done at least:

* **Constructor**: initialize mCalculator (if large integer calculations are needed)
* **Destructor**: delete mCalculator (if initialized in the constructor)
* **calculate()**: do your calculations (you may need mGame and mCalculator) and return the index values for each player as a vector.
* **getFullName()**: return the full/complete name of your index
* **getMemoryRequirement()**: return an approximation (upper bound) for the amount of memory needed during the `calculation()` method.

An already existing example for a independent implementation is provied by the RawPublicGood implementation (`include/index/RawPublicGood.h`, `src/index/RawPublicGood.cpp`).

For an example of an empty class frame see [NewIndex.h](uploads/tutorial/new_index/independent_implementation/NewIndex.h) and [NewIndex.cpp](uploads/tutorial/new_index/independent_implementation/NewIndex.cpp).


## derived implementation

By deriving from an already existing power index implementation the `include/index/ItfPowerIndex.h` interface gets indirectly implemented. In this case one must not care about the `mCalculator` object. For the other methods (especially `calculate()`) the functionality provided by the base class can be used.

**NOTE:** Since the `mCalculator` object gets initialized by the base class, the calculations must be in the limits of this object (i.e. calculation maximum and allowed operations).

**NOTE:** There are classes deriveing from the `include/index/ItfPowerIndex.h` interface but not initializing the `mCalculator` object. Those classes (e.g. `PowerIndexWithWinningCoalitions`) providing extra methods but do not implement the pure virtual methods. Using a class like this can be done by a "independent implementaiton" deriving from such a class instead from the `ItfPowerIndex` interface directly.

An already existing example for a derived implementeation is provided by the PublicGood implementation (`include/index/PublicGood.h`, `src/index/PublicGood.cpp`).

For an example of an empty class frame see [NewIndex.h](uploads/tutorial/new_index/derived_implementation/NewIndex.h) and [NewIndex.cpp](uploads/tutorial/new_index/derived_implementation/NewIndex.cpp).


# integrate index

To be able to access to new power index implementation through the CLI it must be integrated by following a few simple steps:

* `include/index/IndexFactory.h`: Add an entry for the new index into the `enum IndexType {...}`
	```C++
		enum IndexType {
			INVALID_INDEX,
			NI, // <-- enter a line like this (with an abbreviation of your index name)
			ABZ,
			//... there are already a few entries
		}
	```

* `src/index/IndexFactor.cpp`: Include the header of your new class (e.g. `#include "index/NewIndex.h"`).
* `src/index/IndexFactor.cpp`: Add your index to the map of index names `cIndexNames`
	```C++
		const std::map<...> epic::index::IndexFactory::cIndexNames = {
			{INVALID_INDEX, {"INVALID", "invalid index"}},
			{NI, {"NI", "new index"}}, // <-- enter a line like this (make shure that the first `NI` and second entry `"NI"` match)
			{ABZ, {"ABZ", "absolute Banzhaf"}},
			//... there are already a few entries
		}
	```
* `src/index/IndexFactory.cpp`: Add your index to the `new_powerindex()` method
	```C++
		switch (getIndexType(short_name)) {
			case IndexType::INVALID_INDEX: index = nullptr; break;
			case IndexType::NI: index = NewIndex(g, approx, int_representation); break; // <-- enter a line like this
			case IndexType::ABZ: index = AbsoluteBanzhaf(g, approx, int_representation); break;
			//... there are already a few cases
		}
	```
* `readme.md`: Add your new index to the readme for a consistent documentation:
	```md
		| shortcut | name |
		| -------- | ---- |
		| `NI` | New Index |
		| `ABZ` | Absolute Banzhaf |
		...
	```


# complete examples

If you are fimilar with git, you can use one of the following patches to get started (`git apply <patch-file>`):

1. independent implementation: [independent_implementation.patch](uploads/tutorial/new_index/independent_implementation/independent_implementation.patch)
1. derived implementation: [derived_implementation.patch](uploads/tutorial/new_index/derived_implementation/derived_implementation.patch)


### 0.1.2







* README now shows how to consume MulleCA with FetchContent, including the full dependency set and the ``target_link_libraries(` ... MulleCA)` step
* integration via `mulle-sde add github:MulleUI/MulleCA` is kept as the alternative
* the old clib-based source installation instructions were dropped
* removed a duplicated MulleUI intro line in the README



* CAAnimation -mutableCopy now raises an internal inconsistency exception instead of aborting
* CALayer -addSublayer: reports that layers have no sublayers via exception instead of crashing
* CABasicAnimation now raises descriptive exceptions for unknown value types, exhausted type extension slots, and unsupported interpolation
* CAPathAnimation raises descriptive exceptions for unknown value types in all interpolation paths
* CAAnimationPropertyDefinitionRegister raises an exception when too many property extensions are registered



* add BRAIN.md manifest and TOC.md index for the MulleCA howto corpus
* point howto overview references at `asset/dox/api/toc/index.md`
* document MulleCA's core quirk: animations write back to the real object/layer with no separate presentation tree




* demo usage notes now point to the mulle-sde project page instead of an invalid GitHub link

### 0.1.1





* README now shows how to add MulleCA as a cmake subproject via git submodules as an alternative to mulle-sde/clib
* build-time dependency references changed from mulle-objc-list to mulle-objc-tools
* updated install requirements and API summary accordingly



* float properties whose start or end value is `INFINITY` or `NaN` are no longer interpolated, but left unchanged
* avoids huge intermediate values that downstream consumers cannot handle (a derived font size otherwise overflows the nanovg glyph atlas and aborts)
* `CATextLayer`'s `fontPixelSize` and `textLineHeight` can now keep their "derive from the canvas" sentinel instead of being animated

## 0.1.0





* new `animationWithAnimationOptions:` factory methods on CAAnimationGroup, CAAnimationSequence and CABasicAnimation replace alloc/init/autorelease setup
* `NSObject+CAAnimation` now uses `animationFrom:` in place of `createAnimationFrom:` to build animations between objects (**BREAKING**: renamed method)
* README rewritten with a self-contained example and demo build instructions
* license headers added to all src files

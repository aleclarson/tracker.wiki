Typically, you should use `Tracker.autorun` instead of constructing a `Tracker.Computation` directly.

### Options

```coffee
func: Function
async: [ Boolean, Void ]
keyPath: [ String, Void ]
onError: [ Function, Void ]
parent: [ Tracker.Computation, Void ]
```

### Usage

```coffee
comp = Tracker.Computation
  func: -> # Rely on reactive dependencies in here!

# The unique identifier.
comp.id

# The display name. (optional)
comp.keyPath

# Equals true if the computation will be invalidated
# if one of its reactive dependencies is changed.
comp.isActive

# Equals true if the computation is not recomputed
# immediately after it is invalidated.
comp.isAsync

# Equals true if the computation has not yet
# finished computing for the first time.
comp.isFirstRun

# Equals true if the computation needs to be rerun.
comp.isInvalidated

# Sets 'inActive' to true (if needed).
# This must be called if you did not use
# 'Tracker.autorun' to construct the computation!
comp.start()

# Force the computation to be rerun ASAP.
comp.invalidate()

# Sets 'inActive' to false (if needed).
# This must be called to clean up the computation!
comp.stop()

# Run any function after the computation is invalidated.
comp.onInvalidate(func)

# Run any function after the computation is stopped.
comp.onStop(func)
```
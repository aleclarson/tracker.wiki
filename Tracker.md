```coffee
Tracker = require "tracker"

# Equals true if any computation is active.
Tracker.isActive

# The computation that is currently active.
Tracker.currentComputation

# Recompute all invalidated, async computations.
# If 'true' is passed, the recomputations are split across multiple stacks (if needed).
#   This allows other work to be done while invalidated computations are rerun.
Tracker.flush(isAsync)

# Create a computation that runs every time a reactive dependency's value is changed.
# Optionally pass an 'options' object to be used with the 'Tracker.Computation' constructor.
Tracker.autorun(func, options)

# Run any function without reactive dependencies being accidentally
# depended on by 'Tracker.currentComputation'.
Tracker.nonreactive(func)

# Run any function after 'Tracker.currentComputation' is invalidated.
Tracker.onInvalidate(func)

# Run any function after 'Tracker.flush' is finished.
Tracker.afterFlush(func)
```
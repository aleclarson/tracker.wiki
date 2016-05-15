```coffee
dep = Tracker.Dependency()

# Invalidate all depending computations.
dep.changed()

# When the dependency is changed,
# invalidate the given computation.
dep.depend(comp)

# Returns true if the dependency is being
# depended on by at least one computation.
dep.hasDependents()
```
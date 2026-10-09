# Recompute Engine

`Body::recompute()` processes history order. Each feature builds from parameters and resolved dependencies, then placement is applied. Failures remain visible in feature state/error. `ModelPresenter::refreshModel()` normally follows recompute and refreshes presentations.

# ModelPresenter

`ModelPresenter` synchronizes Body and CadViewer. `refreshModel()` recomputes, updates/removes AIS feature objects, updates world bounds, applies visibility policy, and restores selection. Visibility-only refresh avoids geometry recompute.

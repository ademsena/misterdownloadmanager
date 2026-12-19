### Fixed

- **A download refused for space no longer refuses another one started with it** ([#2730](https://github.com/anefzaoui/misterdownloadmanager/issues/2730)):
  a download too big for its drive, started at the same moment as a small one on that drive, could
  make the small one stop with "not enough disk space" too, its space counted as taken while its
  own check ran. A refused download now takes nothing from the others; two downloads that each fit
  but not together are still caught.

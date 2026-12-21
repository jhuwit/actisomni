## Submission

This update removes 'actimetrics' from Suggests. The examples now use the
`acti_count_data` dataset from 'actibase' (>= 0.10.0, now on CRAN) instead.
The next 'actimetrics' release will import 'actisomni', and dropping this
Suggests avoids a circular dependency between the two packages.

It also requires 'asleep' (>= 0.5.0), which checks that the 'asleep' Python
module is recent enough to process data-frame input correctly.

## R CMD check results

0 errors | 0 warnings | 0 notes

## Reverse dependencies

There are no reverse dependencies on CRAN.

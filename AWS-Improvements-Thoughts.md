# Things that may help improve our AWS setup

1. Spread our scanning instances across availability zones.  Instances in separate AZs can't be on the same underlying hardware.
1. Change the tenancy of our scanning instances so we have the entire underlying hardware and don't have to compete with other parties for connections/connection table resources.
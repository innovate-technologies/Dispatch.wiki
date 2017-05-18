Welcome to the Dispatch wiki! This wiki will try to explain the deeper working of Dispatch

## What is Dispatch?
Dispatch was developed at SHOUTca.st to replace CoreOS's Fleet. Over the years we've used Fleet we noticed a few flaws and missings that we wanted to add into Dispatch therefore we chose not to make it a drop-in replacement but an alternative with more of the same workings and features.

## The Dispatch Philosophy
Dispatch was designed on top of a few fundamentals:

1) Communications only go over etcd. One channel makes it more easy to communicate and set up
2) The database should be readable, a simple look into etcd should help understand te deep working and quickly solve problems.
3) Communicate to etcd as less as possible. Fleet made a high usage of etcd, this made it bad at scaling. With Dispatch we thought twice before setting a watcher on etcd. 

## How to understand this as a non technical person?
We're doing our best to make it great!
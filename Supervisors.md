One server per zone is being elected supervisor or leader. The supervisor is like any other member apart from some extra tasks. A supervisor is responsible to watch all other machines for any outage and will act to reorganize the units.

![scheme of supervisor and members](https://static.eyskens.me/dispatch%20supervisors.png)

## Voting
Supervisors aren't quite democratic. To not add unnecessary complications a machine that is elected supervisor stays this till the server dies. 
Once that happens, or at the start of a cluster in a zone a voting process starts. Machines cast a vote for themselves and Etcd will give those incremental numbers. Once the machine casted the vote it will check which one was first and becomes the new supervisor. 

## How to understand this as a non technical person?
![Gopher with headphones and cap on](https://static.eyskens.me/dispatch-gopher-small.png)

*Just imagine a gopher sitting on a Taxi dispatch directing drivers*

*Why not the term dispatcher?* Because we can, and it would be confusing I guess.

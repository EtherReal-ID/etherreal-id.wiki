A contract to generate randomness or pseudo randomness for use by etherReal or any other contract that needs y results from a pool of x entries.


#### Ideas for Sortition.

Sortition may work by a human/machine user (who is rewarded with eth payed by a contract quering the sortion contract.) receiving a list of x number of ethereum addresses (in our case etherReal-IDs) with instructions to return y ethereum addresses (where x > (y*3) ) this set of "random" addresses is added to the a stack as "set A" (B or C etc).  

When a request comes to Sortition for a set of y "random" results a set A, B or C is popped from the stack (which ever is next in the cue) and returned to the querier for a bounty payed in eth.  (I thing the result is deterministic but unpredictable (i.e.pseudo random) as long as you can not control the number and rate of requests / submissions  when sharding is a thing this should be even more difficult to control) 





---
[Sortition on Wikipedia](https://en.wikipedia.org/wiki/Sortition)


This document represents a stepwise description of etherReal 
---

##ID creation- steps

####New user *MR Orange* wants to create an etherReal-ID
---
1. Mr Orange calls an **ID-creation** contract from an ethereum address and the ID-creation contract generates 3 things.
    1. **etherReal-ID** the contract which maintains his credentials / references his attestations and off chain Data (on Swarm or IPFS) and accepts modification via Mr Orange's etherReal-Key.  
    1. **etherReal-Key** contract -  this is the contract that is _authorized_ / _recognized_ as the owner of the etherReal-ID. 
        + This contract is used to control CRUD to the etherReal-ID.  To begin with it is locked to the ethereum address Mr Orange used to set up his ID but with it he can grant/revoke permission to additional devices (for example if he has a phone and a laptop each device should have its own permissions and not use the same ethereum address. If his phone is stolen or his laptop gets hacked he will not loose access to his ID) 
    His etherReal-Key can also store a list of trusted addresses (His family: Mrs Orange, Mr white, Mrs Green; and his Friends: Bob and Craig) who can authorize (by magority vote) to change the ethereum address' that have control of the etherReal-Key.

    1. **etherReal-ADDress _registry entry_** - which is an entry in a public registry that points to his etherReal-ID.
        + this is to allow for others to query an ID they are given. / (in addition the registry needs to permit ID's to be added removed, archived etc to allow for births and deaths and all that.)



##ID credential- steps
#### *Mr Orange* has an "empty" etherReal-ID and he wishes to populate it with information.
---
   
  1. Mr orange adds his-.
    1. name     : Mr Orange 
    1. Address  : 52b baker street
    1. post/zip : code 123 789
    1. age      : 25
    1. etc      : etc
 
  1. He calls for 'attestation' and his request is sent to [Sortition](https://github.com/EtherReal-ID/etherreal-id/wiki/Sortition)  (a contract that picks pseudo random values from a JSON) 
  1. Mr Orange may then select 3 jurors from the list.  (don't know if this helps?)
    1. Juror one : George [x]
    1. Juror one : Henry  [ ]
    1. Juror one : Ingrid [x]
    1. Juror one : Johan  [x]
    1. Juror one : Kelly  [ ]
  1. the jurors are asked to participate  (requests are pushed to their devices via whisper when it is ready - whisper can add more randomness because we will accept the first x respondents from a multi-cast short lived request)
   1.   

##




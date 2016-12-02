In order to create a new etherReal-IÐ you will have to find someone with an etherReal-IÐ and pass him some private data.
You want to protect yourself and be sure that your data will be associated to your wallet and not to the wallet of your validator.

The first thing to do is to call the Pretorian (main ledger) contract and request a new etherReal-IÐ, passing some basic data to be recognized later.

Since in the future there may be many people making requests, and some of them may have similar data, the request is based on a triplet of informations.

The blockchain as limits in termm of performance, therefore we will index each request only by the hashed real-id-card.
Since in different states, different people may have the same real-id-number, if you request a new etherReal-IÐ you then have 24h to cplete the procedure and find someone able to validate you.

After 24h, in the extreme case that another asker in a different state has your same real-id-number, he now can overwrite your request on the index, and has now 24h to complete the procedure and let you restart yours.


***


function requestNewEtherRealIÐ(string name,string id,string location,bool entity)returns(bool){

   _//in case the request is for a etherReal-Ξntity, so the request must come from an existing etherReal-IÐ, otherwise it can come form any kind of wallet. The asker wallet (and its relative password: etherReal-KΞY) will be the controller of the etherReal-IÐ resulting from the registration. The user can change it later or add further etherReal-IÐ or anonymous wallets in order to control it._

   if((entity)&&(!isEtherRealIÐ[msg.sender]))throw;

   _//in case a similar request exist (from similar real-id-card) it is rejected_

   if(idRequest[id])throw;

   _//enables the request using the hashed real-id-card number_

   idRequest[id]=true;

   _//saves the time and gives 24h_
 
   requestblock[id]=block.number;

   _//adds the request to the waiting list, adding the wallet address that will control the etherReal-IÐ_

   request req=new request({name : name,id : id,location : location,owner : msg.sender});

   _//indexes the request using the hashed real-id-card number_

   idRequestsIndex[id]=req;

   return true;

}


***


function resetRequest(string id)returns(bool){

   //after 6000 blocks, anyone with your same real-id-card number (in a different state of the world) can ask to delete overwrite your request on the index

   if(block.number<requestblock[id]+6000)throw;

   idRequest[id]=false;

   return true;

}


***

Now you need a validator, that is a human beeing owning an etherReal-IÐ.
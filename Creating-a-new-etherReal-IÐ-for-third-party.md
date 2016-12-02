Once a request for a new **etherReal-IÐ** is ready (https://github.com/EtherReal-ID/etherreal-id/wiki/Requesting-a-new-etherReal-I%C3%90) and waiting at the Pretorian Main Ledger, someone may ask you to validate him (unless you are creating a **etherReal-Ξntity** by yourself)


***

    //the person will give you his name and id and location

    function Validate(string name,string id,string location){

      //your **etherReal-IÐ** will accept orders only from you
      if(msg.sender!=etherRealIÐowner)throw;

      //Pretorian generates the new etherRealIÐ
      if(!pretorian.registerEtherRealIÐ(name,id,location))throw;

      //save the validated etherRealIÐ
      address temp=pretorian.lastCreated();
      validated.push(temp);

    }


***



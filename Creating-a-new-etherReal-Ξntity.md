In order to create a new etherReal-Ξntity you must own a personal etherReal-IÐ

From that you can call the Pretorian contract and request a new etherReal-Ξntity

(should an etherReal-Ξntity be made by at least 2 etherReal-IÐ ?)


***

    //in case of etherReal-Ξntity real-id-card and location are just fictious

    function requestNewEtherRealIÐ(string name,string id,string location)returns(bool){
       if(msg.sender!=etherRealIÐowner)throw;
       if(!pretorian.requestNewEtherRealIÐ(name,id,location,true))throw;
       return true;
    }
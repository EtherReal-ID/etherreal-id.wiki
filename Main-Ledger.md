Welcome to the etherreal-id wiki!

EtherRe.al Main Ledger

    //stores all recognized smartID for easy check
    mapping(address => bool) public isSmartID; 

    //stores all smartID names
    mapping(address => string) public smartIDnames;

    //stores real-id-card number (pre-hashed) 
    mapping(address => string) public smartIDid;

    //for easy check whether a real-id-card is registered
    mapping(string => bool) public smartIDidCheck;

    //stores real-id-card number (pre-hashed) 
    mapping(address => string) public smartIDpassport;

    //for easy check whether a spassport is registered
    mapping(string => bool) public smartIDpassportCheck;

    //list of all registered secondary wallets (not strictly necessary, simplifies third party development)
    mapping(address => address[]) public smartIDwallets;

    //for easy check whether a secondary wallet refers to an existing smartID
    mapping(address => bool) public registeredWallets;

    //find out the referring smartID for a secondary wallet
    mapping(address => address) public registeredWalletsOwner;

    //holds temporary the new-id-request while in standby
    mapping(address => string) public waitingIDcard;   

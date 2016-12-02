An etherReal-IÐ is the sum of a users credentials, digital relationships and other attested information, particulaly the interconnections with the etherReal-IÐs of others. The etherReal-IÐ stores this information in a VouchSafe


## smartID data structure. 


    open        =   Data is both unencrypted (in the clear) and searchable by anyone  (ie what you can find on google)
    hidden      =   Data is publicly known to exist but is inecsessable without decryption key  
    private     =   Data is verifiable but not searchable without authorisation
    cunstom     =   user can switch from public / hidden / private
    secret      =   Data is encrypted and   
    fixed       =   Noting can ever change this value.
    validate    =   data can not be included until verified by third party

    (GEN)       =   Created during smartID generation
    (USR)       =   Can be updated/modified by user
    (IMP)       =   Imposed by the system.  as a result of user actions
							

### string public standard = 'etherRe.al 0.1';



                                          C.R.U.D = Create, Retrieve, Update, Delete

       Variables                             Create    Retreave   Update     
                                                                  Delete

    string public name;                 //  (GEN)                  fixed  

    //birthday unix time
    uint public birthday;               //  (GEN)                  fixed

    //owner birth location
    string public bornlocation;         //  (GEN)                  fixed   

    //State issued credentials  
        (e.g. passport, id card number)       
    string public state-issued-id;      //  (USR)                  fixed     
    string public passport;             //  (USR)                  fixed   
    string public birth certificate     //  (USR)                  fixed   
    string public national insurance No.//  (USR)                  fixed   

    //the wallet controlling the smartid
    address public smartIDowner;        //  (MOD)       custom        

    address[] public wallets;           //  (MOD)       custom     

    address[] public family;            //  (MOD)       custom     

    //real address
    string public physicaladdress;      //  (MOD)       custom     

    //email
        (can have many)    
    string public email;                //  (MOD)       custom     


    address[] public validators;        //  (MOD)       validate     
    uint[] public validatorsWhat;       //  (MOD)       validate   

    address[] public validated;         //  (MOD)       validate   
    uint[] public validatedWhat;        //  (MOD)       validate   

    //last time image was updated
    uint public lastImageUpdate;        //  (IMP)       validate   

    //last time a validation was made
    uint public lastCheck;              //  (IMP)       validate   

    bool public checkemail;             //  (IMP)       validate   
    bool public checkaddress;           //  (IMP)       validate   
    bool public ispopa;                 //  (IMP)       validate   
    bool public checkimage;             //  (IMP)       validate   

    //how many times id was checked
    uint public idcheck;                //  (IMP)       validate   

    //how many times passport was checked
    uint public passportcheck;          //  (IMP)       validate   

    //how many times image was checked 
        (or each of the previous images!)
    uint public checkimageamount;       //  (IMP)       validate   

    //amount complaints
    uint public blackflags;             //  (IMP)       validate

    //points
    uint rating;                        //  (IMP)       validate


    //wallet automatism
    mapping (address => uint256) public allowance;
    uint[] public allowances;
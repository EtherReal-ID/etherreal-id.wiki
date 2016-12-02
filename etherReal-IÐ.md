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

    string public name;                 //  (GEN)       fixed  

    //birthday unix time
    uint public birthday;               //  (GEN)       fixed   open?

    //owner birth location
    string public bornlocation;         //  (GEN)       fixed   open?

    //State issued credentials  
        (e.g. passport, id card number)       
    string public state-issued-id;      //  (USR)       fixed   hidden  
    string public passport;             //  (USR)       fixed   hidden
    string public birth certificate     //  (USR)       fixed   hidden
    string public national insurance No.//  (USR)       fixed   hidden

    //the wallet controlling the smartid
    address public smartIDowner;        //  (MOD)       public  custom  

    address[] public wallets;           //  (MOD)       public  custom

    address[] public family;            //  (MOD)       public  custom

    //real address
    string public physicaladdress;	//  (MOD)       public  custom  (may change time after time)

    //email
        (can have many)    
    string public email;                //  (MOD)       public  custom


    address[] public validators;        //  (MOD)       public  validate
    uint[] public validatorsWhat;       //  (MOD)       public  validate

    address[] public validated;         //  (MOD)       public  validate
    uint[] public validatedWhat;        //  (MOD)       public  validate

    //last time image was updated
    uint public lastImageUpdate;        //  (IMP)       public  validate

    //last time a validation was made
    uint public lastCheck;		//  (IMP)       public  validate

    bool public checkemail;		//  (IMP)       public  validate
    bool public checkaddress;           //  (IMP)       public  validate
    bool public ispopa;                 //  (IMP)       public  validate
    bool public checkimage;             //  (IMP)       public  validate

    //how many times id was checked
    uint public idcheck;                //              public  validate

    //how many times passport was checked
    uint public passportcheck;		//              public  validate

    //how many times image was checked 
        (or each of the previous images!)
    uint public checkimageamount;       //              public  validate

    //amount complaints
    uint public blackflags;		//   (IMP)      variable validate

    //points
    uint rating;			//   (IMP)      variable validate


    //wallet automatism
    mapping (address => uint256) public allowance;
    uint[] public allowances;
etherReal-AÐÐress

etherReal-AÐÐress is the hash of a human readable/memorable number inspired by the Icelandic Kennitala/kennitölur system.


An etherReal-AÐÐress is a unique and immutable, publicly accessible address used to reference a persistent etherReal-IÐ no matter whether the user looses forgets or changes their etherReal-KΞY the etherReal-AÐÐress for a given etherReal-IÐ will remain the same.


From Wikipedia, the free encyclopedia

The kennitala is the Icelandic national identification number used to identify individuals and organisations including schools, corporations and other institutions.

###kennitala OUTLINE

        ddmmyy-rrcC  -  The Kennitölur has ten digits
            d = day, m = Month, y = year, r = random, c = checksum, C = century.
        ddmmyy-xxxx  -  The first six digits represent the date of birth (DDMMYY) 
        xxxxxx-rrxx  -  The 7th and 8th are random
        xxxxxx-xxcx  -  the ninth is a check digit,  where c = 11 - ((3xd + 2xd + 7xm + 6xm + 5xy + 4xy + 3xr + 2xr) mod 11)
            The same formula is used for non human organisations and companies, 
            where the registration date is used +4 to the first (month) digit, this separates organisations from humans.
        xxxxxx-xxcC  -  and the tenth indicates the century of the individual's birth: '9' for 1900–1999, '0' for 21st C and so on. 



Like the Kennitala, an etherReal-AÐÐress is not for authentication in itself because they are entirely public.  And given that it should take time for the sytem to gain adoption there are two forms of etherReal-AÐÐress the first being in the test/playground condition which creates a ephemeral-AÐÐress based on the creation date and the second being the permanent etherReal-AÐÐress. A proposal for the human readable / memorable scheme is as follows.

Given that it is easer for most people to remember small sequences the etherReal-AÐÐress is comprised of three sections.   The first [section] is the date of birth (which most people will already remember easily)
The second section is 

###etherReal-AÐÐress outline  
####1st draft 

* ddmmyy-[xxxx]-[xxxx]  -  The AÐÐress has [x] digits in three sections
    + d = day, m = Month, y = year, C = century 

Section *1*
* ddmmyyC-[xxxx]-[xxxx]  -  The first x digits represent the date of *birth* OR *registration*
    + (ddmmyyC or Cyymmdd) or other.  which should be flexible enough to encoded in a schema appropriate to the culture of origin.  (n.b. There are many situations in which d.o.b. infomration will not be accurately known.)  

Section *2*
* [xxxx]- -[xxxx] - the second group
     + the fisrst Hexadecimal digit represents the encoding preference of the user. 0 = ddmmyy 1=yymmdd and so on. 
     

Section *3*
* [xxxx]-[xxxx]- 
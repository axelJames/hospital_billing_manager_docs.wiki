1. Pharmacy gets a module through which they can view the prescription if they type in 
Module given to pharmacy.
1. login
    * pharmacist logs in with given user_name & password. 
1. view prescription 
    * enter prescription no. & a random key ( printed on the prescription given to the patient) 
    * validate the key & prescription number. if valid, then
        * show prescription
1. edit prescription draft.
    * edit access to qty. of medicine provided (individual)
        * max. qty to be entered will come as placeholder in form against each medicine.
        * qty. entered <= qty. given in draft. (check)
    * total amount
    * bill number (mandatory). 
1. submit of edited prescription, 
    * send draft to prescription module (which will update the prescription draft shown to the next pharmacy, etc)




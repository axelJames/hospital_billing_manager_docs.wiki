 
### Module given to pharmacy.

* fields in interface for pharmacist :
	* patient name, id, prescription number.
	* medicine list, quantity required  , auto-filled price. 
	* field to fill bill number 
	* total amount
	* editable fields : qty (<= qty required), price, bill number

1. login
    * pharmacist logs in with given user_name & password. 
1. view prescription 
    * enter prescription no. & a random key ( printed on the prescription given to the patient) 
    * validate the key & prescription number and `current_pharmacy` is own `pharmacyID`. if valid, then 
        * show prescription
    * If invalid show appropriate Error message
        * "Key and prescription no Not matching"
        * "Non availability certificate is not issued from `current_pharmacy`" 
1. edit prescription draft.
    * edit access to qty. of medicine provided (individual)
        * max. qty to be entered will come as placeholder in form against each medicine.
        * qty. entered <= qty. given in draft. (check)
    * total amount (mandatory).
    * bill number (mandatory). 
1. submit of edited prescription, (Automatic Bill Generation from the edited Prescription )
    * send draft to prescription module (which will update the prescription draft shown to the next pharmacy, etc) (Also copy `section` from **prescription** to **pharmacyBill** , Update `RemainingQuantity` in **prescription** table)
###NB:
1. As is currently practiced, pharmacist will have to mark the medicines given on the printed prescription present  with the purchaser.
Other options : ( all these options are given as a backup plan so that if network fails, other pharmacy will still know what all medicines are yet to be given)
    1. module can print the draft of medicines catered by this pharmacy. (provided, it is given access to pharmacy's printer.)
    1. since pharmacy gives a copy of its bill to the patient, this could be used by the next pharmacy.

 


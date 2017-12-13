# add questions / notes about modules here. will help to improve module design. We can remove later. use as a scratchpad .


prescription module :
--------------------
* how to start ? what to use to add prescrip. (to get the interface)? patient name, kbf id, option?
     - Unique ID is used to access Prescription . There Should be an option to search Patient
* check to be done, whether acc. exists.
* if no, :(
* fields for prescription entering interface. 
    * autofill what all ? (name, id, choose details)
		* doctors name ? (editable : auto. from patient details (main doc), edit->dont save), name, id
    * medicine addition (what all fileds? generic name, qty., contain usage instrns?, mark as given / not given, and ?
		* date, generic name, qty (autofill, editable), pres.no., usage instruction (default usage, 101etc, days,#, afterfood etc, option other edit)
		* availability check box check => full# (editable), generate prescription with all meds for print (mark already given meds.) 
		* bundle - select -> add # rows. editable.
    * generate prescription number ?
    	* (2digit prefix year) + (6 digits)
    * autofill using previous prescriptions ? how previous? (pre, pre pre, .. ), auto-fill options? load whole prescription? select which meds. to load (load prescrip. to screen, give checkboxes)?
    	*	click button - populate / unpopulate. just previous. whole prescription (edit), med. remove, add, pull first then others. 
    * if autofill, show autofill meds. in diff. color? to know which meds. have already been edited. 
    	* later stage. 
    * if autofill with prev. prescription? load qty? load usage ? 
    	* already mentioned.
    * look for duplicates of medicine in prescription? 
    	* yes. point out if found. give option to remove row.
* on click save, show preview (not another save button, just preview, without all the check boxes and stuff.).
	* in print, list each med. once. indicate given, not, partial with qty.
* edit option. in case save and then spot err.
	* cancel prescr. , dont delete. 
	* again operator makes prescription.
	* error can be identified only at the hospital pharmacy end. 
	* how long to allow changes ? to just previous prescription?
		* edit before print, cancel for 10min after print. need explntn for cancellation.
* edit other prescriptions? or just last prescription ? lock presc. edit after printout taken? is that okay?
	* prescrip of last 10min


* save logged in operator's id with prescript.?
	* save, dont print
* random number generate (how long, numeric only?, how to, discard after all bills in?)
	* 4 digits, numeric. 

fields :

* max. storing table.
	* generic name
	* generic id.
	* price (max. price if available in one of the regd. pharms. else , the estimate entered by the pharmacist (hsp)
	* flag : available in one of the pharms?
	* 	


* med. list storing table.
        * 

*	med not in either pharms list - doc prescribes - 
	* give pharmacist(hosp) option to add the med. in the max. storing table. with available in the pharmacies as false. 
	* he enters estimate (pref. mrp). 
	* 
	* we add it to the prescrp. draft sent to the pharms. highlight to show that not in list. 
	* if pharm. enters med. (they are giving it), 
		* autogenerate an update med. price req. using the fields and send.
		* follow discrepancy checks as always.  
	* billing process goes on. on save, give message that req. for update has been sent. 
	* in the system, treat it as a price update. on price update approval, check if the "avail. in one of pharms" flag,
		* if true, update the price.
		* else, 
			* add another row.
			* single table for pharms -> place price in correct pharm. set the price in other pharms to 0. when checking prices, 0 -> not present. 
			* update the flag 
			* discard the estimate entered by the pharmacist. 
			* replace with this price.
	

pharm. module :
---------------
* make unsettled prescription avail. to pharm 1. (dont show it to pharm 2 now?)
	* 1. not to 2.
* karunya closes at 5. opens at ?
	in remaining time , make available to pharm. 2. and pharm. 1. 
* karunya leave , then operator has to change option. reason.
* option to add med. which is not in database given by phram. (in case med. available in phram. but not found in database) 	
*
* pharmacist edit ? :
	* enter prescription no. 
	* enter random number. 
	* valid ?
	
----------------------------------------------------------------------------	
	
	
* options / interface for pharmacist :
	* 


login module
------------

* login id / name ? password?
* finger print : are we implementing ?
* make log. 
* keep track of wrong entries ?
* how many users per role login at a time?
* restrict login for user to certain machines?
* how long each session? same for all users?
* keep track of #activity stats.?
* 


user registration / management
------------------------------
* merge ?  with which module?
* what details? name, hospital id? and ?
* who adds? only admin?
* sanction : just admin?
* log sanctioner's name? creators name?
* assign role. 
* remove user. what details to remove from db (if any)?
* change role for user after registration?
* usage reports? to whom?


permissions :
-------------
* insert prescription initial
* register user
* sanction user reg?
* register patient
* sanction price update
* bill verify / close
* patient account initiate ? modify
* cath lab. replicate permissions for cath lab or check multiple permissions?
* cath. lab pharmacy(?). (deduct amt.s frm patients accnt.)

bill settlement :
-----------------
* keep track of : bill no., prescription no., draft (med. names - qty - entered price - per pharm.)
* for a bill settlement :
	* in system : a draft from pharm. : contains : list of med. names, qty given, price taken (per med.), total amt, bill num, presc. num, date-time, log of pharmacist(if reqd.)
		* are we keeping track (taking the info from pharm.) of which brand of the med. was given?
	* checks : for each med., price in draft <= max. price for pharm. for this med. ?  
		* yes : confirm (only total amt. needs to be checked by operator)
		* no : flag as discrepancy. highlight medicin(s) with discrep.. popup option to ask fr price update / notify pharm ? 
	* operator prints out confirmed list. verifies. system needs to know. so : approve all option ( show all as checkd. allow to uncheck)
	* log operator id with each approval, time etc.

* on approval :
	deduct amt from patient account. messaging system?


cath. lab:
----------
* what is the process of transfering a patient / his accnt. to cath. lab ?
* list of procedures. 
* add / remove / update procedure / its cost.
* packages

Report Generation:
----------
* What are details to be included in Enrollment slip (card/ slip given at registration) ❓ 
* what are the details required in generating detailed statement of (Approved) Bills ❓ 


miscellaneous :
---------------

* what passwords for users?
* password / id / name changes for users / admin?
* investigative procedures (blood test, scan, etc., appntment charges (if present)). for both main and cath. lab accnts, where does this addition happen?
* 

* How to Store Bundle/Kit
    ## MedKits
        - json object (Containing Generic/Brand names of Medicines and their price)
        - Total Amount
* How to Store Procedures ? Is it required ?
    ## procedurelist
        - procedurename

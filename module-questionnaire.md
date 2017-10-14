# add questions / notes about modules here. will help to improve module design. We can remove later. use as a scratchpad .


prescription module :
--------------------
* how to start ? what to use to add prescrip. (to get the interface)? patient name, kbf id, option?
     - Unique ID is used to access Prescription 
* check to be done, whether acc. exists.
* if no, :(
* fields for prescription entering interface. 
    * autofill what all ? (name, id, choose details)
    * medicine addition (what all fileds? general name, qty., contain usage instrns?, mark as given / not given, and ?
    * generate prescription number ?
    * autofill using previous prescriptions ? how previous? (pre, pre pre, .. ), auto-fill options? load whole prescription? select which meds. to load (load prescrip. to screen, give checkboxes)?
    * if autofill, show autofill meds. in diff. color? to know which meds. have already been edited. 
    * if autofill with prev. prescription? load qty? load usage ? 
    * look for duplicates of medicine in prescription? 
* on click save, show preview (not another save button, just preview, without all the check boxes and stuff.).
* edit option. in case save and then spot err.
* edit other prescriptions? or just last prescription ? lock presc. edit after printout taken? is that okay?
* save logged in operator's id with prescript.?
* random number generate (how long, numeric only?, how to, discard after all bills in?)


pharm. module :
---------------
* make unsettled prescription avail. to pharm 1. (dont show it to pharm 2 now?)
* pharmacist edit ? :
	* enter prescription no. 
	* enter random number. 
	*valid ?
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

miscellaneous :
---------------

* what passwords for users?
* password / id / name changes for users / admin?
* investigative procedures (blood test, scan, etc., appntment charges (if present)). for both main and cath. lab accnts, where does this addition happen?
* 


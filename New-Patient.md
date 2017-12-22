### Input fields
- Patient name  (string max. 30) \*
- Age of Patient (small int) \*
- ID
	1. ID card type ( aadhar, Ration Card, Voters ID, Driving Licence, PAN card, Others) \*
	2. ID number (taken from front-end 20 chars) \*
- Address Split into multiple fields - 
    - address 1 \*
    - address 2 
    - city \*
    - state
    - pin code		
			
- Hospital Referance NUmber (Fill from Preautherization letter IP Number) (char 20) 
- Date of admission (Date field ) (Fill from Preautherization letter)
- Date of Application for KBF  (Date field ) (Fill from Preautherization letter)
- RSBY Card Number (20 Chars)
- Name of Relative and Relationship with patient( Not Mandatory) 
- account_funds_privilage( KBF/ RSBY / Ardram / self/ other) and their priorities (KBF -> primary by default , For other funds, priority can be changed. For each fund other than KBF needs Amount (Default:0)) 
- Order Number (20 Chars) *
- Date of Pre-Autherisation Letter
- KBF reference number (20 Chars) \*
- Amount Recommended by Hospital  (7 digit Int)
- Amount Applied from the KBF (7 digit Int)
- Fund allocated  \* (7 digit Int)
- PreAuthorized /Santioned () (Choose One ) \*
- Phone number (11 digit Int)
- Disease \* (50 chars)
- Treatment procedures recommended (100 chars)
- Section (General / CathLab) (Default : General) (Choose One)
- Doctor
- Remark (150 chars)

### Buttons
- Submit  
    Should display a page with the details entered and a button for printing enrolment slip. It should also initiate [this](https://github.com/immkg/hospital_billing_manager/wiki/Account-workflow#during-patient-registration).
 

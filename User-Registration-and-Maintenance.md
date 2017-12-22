#### Different kinds of users(roles) include:
* Doctors
    - Patient listing
    - View prescription
    - new prescription
    - Medicine listing
    - Request to add new medicine
* Prescription entry operator
    - Patient listing
    - View prescription
    - new prescription
    - Medicine listing
    - Add new kit(bundle)
    - Close prescription(with doctor's on paper approval)
    - Request to add new medicine
* Data Entry Operators
    - View bills 
    - Approve bills
    - Add new bill 
    - Cover letter generation  
    - New Patient 
    - Utility certificate  
    - Reports 
        - Patients
        - KBF account
        - Cathlab report
        - Suppliers 
        - Pharmacy  
* Superintendent
    - Approve price change
    - Approve addition of new medicine
* Admin
    - Bulk changes in Medicine Prices (Upload from file)
    - Add opening Balance for all (including patient) account and edit patientAccountSummary , Accountbalances Tables 
   - [Adminstrator Tab](https://github.com/immkg/hospital_billing_manager/wiki/Dashboard#dashboard) 
* Section clerk
    - Approve Bills  and generate Payment Order Drafts, covering Letter , Detailed Statement of Bills 
    - Settling Pharmacy/ Supplier Bills
    - View Approved/ Verified Bills
* Pharmacist(internal)
    - Patient listing
    - View prescription
    - new prescription
    - Medicine listing
    - Add new kit(bundle)
    - Close prescription(with doctor's on paper approval)
    - Request to add new medicine
* Pharmacist(external pharmacy)
     - view (current version of )prescription after entering random code. Also allow Generate bills with Bill number and BillDate(Default:CurrentDate). (Select med, and change quantity given and price if modification is required. If price is higher thanthat in database, automatically generate request for price change and pop-up)
View is allowed only if `current_pharmacy` in **Prescriptions** is set to own `pharmacyID`. if `current_pharmacy` is not set to own `pharmacyID` then show a error "Non availability is not issued from `current_pharmacy`"
     - view own Bills (show status , bill_date (from , to )filter)
     - Edit own Bills with conflict (only prices can be edited) (Total Bill amount should not increase than the original)
     - request to add Medicine
     - request for price change (More than one medicine at a time) 
     
* Cath lab Technician
    - Patient listing
    - View prescription
    - new prescription
    - Medicine listing
    - Add new kit(bundle)
    - Close prescription(with doctor's on paper approval)
    - Request to add new medicine
* Nurse

#### Department
* Management
* General 
* Cathlab
* ExternalPharmacy
* InternalPharmacy
* Cardiology
* Nephrology
* Urology
* Cancer
* Surgery

N.B : For Admin and Superintendent are in `Management` Department. Doctors are in * Cardiology/ Nephrology/ Urology/ Cancer/ Surgery Departments. Pharmacist are in ExternalPharmacy/ InternalPharmacy Department. Others should be either in General or Cathlab Department.

#### Should be able to set different permissions.
* Register Patients
* Users Maintenance 
* View Prescription
* Add new prescription
* Add patient accounts.
* Add new medicines to the database
* Add new pharmacy.
* Add new Supplier
* View patient details and expenditures
* Make new transactions (Separate for patient, Supplier, KBF, Cathlab, Pharmacy)
* View Cathlab Supplier Bills in Bill list 
* View Cathlab Pharmacy Bills in Bill list 
* View General Section Bills in Bill list
* View Bills Generated specified by Pharmacy name or ID (For External Pharmacy) 
* Add Pharmacy Bills
* Add Supplier Bills
* Approve pending bill settlements due to price changes.
* Approve Bills and Generate Draft Payment Order
* Settle Bills and generate Payment Order, Covering Letter and Bill Statement
* Own Profile Management (Change password)
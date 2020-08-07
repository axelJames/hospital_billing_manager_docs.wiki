# Dashboard
Sidepane will show the tabs and subtabs depending on the role of the user logged in. The main pane will display the topmost subtab expanded.
### Sidepane
- Patients
    - Patient listing. (Tables :-> patients, patientTreatment, patientAccount, patientTransactions)

        There should be options for search based on filters and pagination. The expanded tab shows the list of all patients in the order of date of registration(newest first). Options for discharge/readmission, edit, update refund status/cheque no and close shall be given. On closing, prompt to enter cheque number if returned amount is returned to govt. and status of treatment. On discharge, prompt for status of treatment. Store dates of the same.
    - New Patient 
(Tables :-> patients, patientTreatment, patientAccount, KBFmainTransactions, cathlabTransactions, patientTransactions, patientAccountSummary, accountBalances)

        The expanded view should show the form to add a new patient. It should initiate transactions as listed in the workflow.
    - Utility certificate  (Tables :-> patients, patientTreatment, patientAccount, patientTransactions)
        The expanded view shows a list of patients with search filters with a checkbox. It should be possible to add a cheque number and other details for the selected patients(if the details are not already present) and generate utility certificate. This may also initiate the transactions for returning money to the government.
    - Report   (Tables :-> patientTransactions )
        The expanded view may ask for some patient id and generate a report of his transactions.
- Prescription
    - View prescriptions   (Tables :-> prescriptions)
        The expanded view may ask for some patient id and show his/her all prescriptions(newest first). On click, expand to full prescription along with "close" option(reason should be entered and stored in `closing_reason` field of **prescriptions** Table).
    - New prescription (Tables :-> prescriptions, pharmacyDrugs, genericDrugs )
        The expanded view should show the form to add a new prescription. It should set the fields given in the workflow. There should be provision to change default order of pharmacy. Show a small div for changing order of pharmacy priority (Up/Down or Dragging)
- Medicines
    - Medicine listing (Table :-> pharmacyDrugs, genericDrugs )
        Show the list of medicines.
    - Approve add new medicine (Table :-> pharmacyDrugs, genericDrugs )
    - Request to add new medicine (Table :-> pharmacyDrugs, genericDrugs )
    - Request to update medicine prices (Bulk) (Table :-> pharmacyDrugs, genericDrugs )
    - Approve price change  (Table :-> pharmacyDrugs, genericDrugs )
        The expanded view may show the list of drugs for which price change was requested. It should show the date of the request, the old price and the new price along with checkboxes for approval.
    - Add new kit  (Table :-> pharmacyDrugs, genericDrugs , medKits)
        The expanded view should be able to take in a list of medicines and a name for the kit.
- Cathlab
    - Add a new procedure type (Table:-> procedurelist)
    - Add a new procedure (Table :-> procedures, procedurelist)
    - View procedures  (Table :-> procedures, procedurelist)
        View the details of procedures(filtered by a patient Id) and edit the selected procedure date.
    - Add supplier bill (Table :-> supplierBills, procedures)

        
- Pharmacy Bills
    - Approve bills (Tables :-> pharmacyBills, draftPaymentOdrs)
       - Choose Pharmacy(*), Bill date (from, to). Verified but not settled bills are displayed in one tab and conflicted in the other. (Bill Listing with same Fields as in view Bills)
       - Use check boxes to select bills to be approved. (With Select All Option) 
       - On Click show Bill details
       - Display the total amount of all selected bills.
       - Enter a Pharmacy Statement Letter number(*) and Date. 
       - Button to view and save Draft. 
( In **draftPaymentOdrs** Table Add corresponding Entry. In **pharmacyBills** Change payment_order_num to be the `draft_number`(forign key) of **draftPaymentOdrs** and change the status to `Approved`)
    - Settle Bills(Tables :-> pharmacyBills, draftPaymentOdrs, cathlabTransactions, KBFmainTransactions, accountBalances, pharmacyTransactions)

       - view Drafts (Get details from **draftPaymentOdrs**) 
           - Delete Draft ( Filter Bills with `payment_order_num` in **pharmacyBills** matching the current `draft_number` and status `Approved`. For all those bills clear `payment_order_num` to null and status to 'verified' )
           - Settle and Generate Payment Order, Covering Letter, Detailed Statements. Also Prompt for cheque Number and Date. (Filter Bills with `payment_order_num` in **pharmacyBills** matching the current `draft_number` and status `Approved`. For all those bills fill payment_order_number and OrderDate and change status to `Settled`. Add Entry to **paymentOrders** Table. Delete Entry from **draftPaymentOdrs** Table. Also Add Entry to Corresponding Transaction Tables)

    - View bills  (Filters: Pharmacy name, From date, To date, Status) (Tables :-> pharmacyBills)
        A list of all bills.
        - Bill Number, Bill date, Prescription ID, Patient name and ID, Pharmacy name, Amount
        - Print Option

    - Add new bill (Tables :-> pharmacyBills, prescriptions, patientTransactions, KBFTransactions) 
        The main tab will have a form to take a new bill. This may initiate a reimbursement or transaction from patient account to KBF account if necessary. Reimbursement is only option if `reimbursementOnly` flag is set in prescription. reimbursement bills are visible only to the operator. 
- Supplier Bills (Tables :-> supplierBills, draftPaymentOdrs, cathlabTransactions, accountBalances, supplierTransactions)
    -  Similar to Pharmacy Bills (**supplierBills**, **supplierTransactions** Table is used)
- Administrator
    - Bulk changes in Medicine Prices (Upload from file)(Table :-> pharmacyDrugs, genericDrugs )
    - Add opening Balance for all (including patient) account and edit patientAccountSummary , Accountbalances Tables (Table :-> patientAccountSummary , Accountbalances ) 
    - View users  (Tables :-> UsersTable, RolesTable)
        A list of users with options for editing details and roles and delete users.
    - Add/Modify/delete user  (Tables :-> UsersTable, RolesTable)
        - ( employee_id ,[designation (eg. Doctor, Data Entry Operator, etc.)](https://github.com/axelJames/hospital_billing_manager_docs/wiki/User-Registration-and-Maintenance) ,[Department](https://github.com/axelJames/hospital_billing_manager_docs/wiki/User-Registration-and-Maintenance#department) , Name , Username , password)
    - New role (Tables :-> RolesTable)
        The operator may belong to one or more sections (cath lab/general). Views should be filtered on the same.
    - Add/Modify/delete pharmacy (Tables :-> pharmacies)
    - Add/Modify/delete supplier (Tables :-> suppliers)
    - View suppliers  (Tables :-> UsersTable, RolesTable)
        A list of suppliers with options for editing details and roles and delete suppliers.
    - Backup
        All databases. 
    - Delete old patient records (Tables :-> patients, patientTreatment, patientAccount, accountBalances, patientTransactions)

        Delete patient records with closing date older than 6 months/ 1 year.
- Accounts (Tables :-> cathlabTransactions, KBFmainTransactions, supplierTransactions, pharmacyTransactions, accountBalances)
    - KBF
    - Cathlab
    - Suppliers  
        The main pane should show the details including transactions, to be given amount etc and option to transfer money.
    - Pharmacy

        
## Notes:
- KBF main account has an opening balance.
- KBF main account should maintain the balance amount to be given to each pharmacy.
- Cathlab should have an opening balance.
- Cathlab account should maintain balance to be paid to suppliers.
- Cathlab account should maintain amount to be paid back to KBF.

Following will be maintained indirectly using 'Patient Account Summary' table.
- KBF main account should maintain the amount preauthorized but not received from govt.
- KBF main account should maintain the amount to be paid back to the government. 

## During patient registration
1. Make New Entry in 'patientInfo' , 'patientTreatmentInfo' 'patientAccount', 'patientAccountSummary', 'Account Balance' tables with Unique 'PatientID' and Unique 'Account number'. All Tables are populated at once (Some data may be repeated).
1. If preauthorized but money not received, then add the amount to the 'Amount to be received from govt.' field in 'Patient Account Summary ' table. Set the Preauthorized /sanctioned field to preauthorized and 'Fund Allocated' field in 'Patient Account Details' table.
2. If money is received at registration time, add amount to 'Amount received from govt.' field in 'Patient Account Summary ' table. In 'Patient Account Details' table, set the fields 'Fund allocated order number', 'Preauthorized/Sanctioned' and 'Fund allocated'.
3. In both the above cases
    - If the patient is not to cath lab section, make an entry in 'KBF main account transaction' table. In ' Patient Account Transaction' table, make corresponding entry. Also Edit 'Account Balance' Table
    - If the patient is to cath lab section, make an entry in 'KBF main account transactions' table to transfer money to cath lab account and also make an entry in 'Cathlab account transactions'. Also, make another entry in 'Cathlab transaction account' to transfer money to the patient account. In Patient Account transaction' table make corresponding entry. Also Edit 'Account Balance' Table.

## When money is received from Govt.
1. Add new Entry(row) to 'KBF main Account Transactions' Table (following steps have to done for each patient covered in following Order).Also Edit 'Account Balance' Table
1. In 'Amount to be received from govt.' field in 'Patient Account Summary ' table, reduce the corresponding amount.
2. In 'Amount received from govt.' field in 'Patient Account Summary ' table, add the corresponding amount. 
3. In 'Patient Account Details' table, set the fields 'Fund allocated order number', 'Preauthorized/Sanctioned'.

## Patient discharge
1. If the patient is in cath lab section, then in 'Patient Account transaction' table make an entry to transfer money to Cathlab account. In 'Cathlab transaction Account' Make two entries: 1. from Patient to cath lab 2. from Cathlab to KBF main account. In 'KBF main account transaction' make corresponding entry. Also Edit 'Account Balance' Table
2. If the patient is not in Cathlab section, then in 'Patient Account transaction' table make an entry to transfer money to KBF main account. In 'KBF main account transaction' make corresponding entry. Also Edit 'Account Balance' Table
1. In both the above cases, in 'Amount to be returned to govt.' field in 'Patient Account Summary ' table, add the corresponding amount. 

## After returning money to govt.
1. In 'KBF main account transaction' add Entry Showing the transfer of Money from KBF main Account to Govt.(It can be a Bulk Transfer) (Following has to be done for each patient whose money has been returned). Also Edit 'Account Balance' Table
1. In 'Amount to be returned to govt.' field in 'Patient Account Summary ' table, reduce the corresponding amount.
2. In 'Amount returned to govt.' field in 'Patient Account Summary ' table, add the corresponding amount. 

## Prescription generated
1. Set the 'Total Estimated amount' in Prescription
2. Add to 'Amount Blocked' in 'Patient Account Summary'.

## Bills verified and to be settled
1. In 'Patient Account Summary' table reduce the amount in 'Amount blocked' and check prescription can be closed or not. Close Prescription if possible
2. In 'Patient Transaction Account' table, add entry from patient account to Pharmacy/suppliers . Also Edit 'Account Balance' Table.
3. In 'Patient Account Summary', increase 'Amount Spent'
4. In 'KBF main account transaction' Add entry showing Patient account to KBF main Account Transfer . Also Edit 'Account Balance' Table.


## Bill settling 
1. In 'KBF main account transaction' add entry showing (Bulk) Transfer Amount(corresponding to some number of bills) to Corresponding Pharmacy. Also Edit 'Account Balance' Table
2. Add the corresponding Transaction to 'Pharmacy Account Transactions' Table. Also Edit 'Account Balance' Table to Add Amount to Pharmacy Account. 
## Reimbursement 
1. In 'Patient Account Summary', increase 'Amount Spent'
2. In 'Patient Transaction Account' table, add an entry with type 'debit by reimbursement'. Purpose, Bill number should be added manually. Also Edit 'Account Balance' Table.



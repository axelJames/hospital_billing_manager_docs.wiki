## Notes:
- KBF main account has an opening balance.
- KBF main account should maintain the balance amount to be given to each pharmacy.
- Cathlab should have an opening balance.
- Cathlab account should maintain balance to be paid to suppliers.
- Cathlab account should maintain amount to be paid back to KBF.

Following will be maintained indirectly using **patientAccountSummary** table.
- KBF main account should maintain the amount preauthorized but not received from govt.
- KBF main account should maintain the amount to be paid back to the government. 

## During patient registration
1. Make a new entry in **patients**, **patientTreatment**, **patientAccount**, **patientAccountSummary**, **accountBalances** tables with unique `ID` and unique `AccountNo` fields. All Tables are populated at once (Some data may be repeated).
1. If the `fund_status` is preauthorized but money not received, then
    1. Add the amount to the `debt_of_govt` field in **patientAccountSummary** table.
    1. Set the `fund_status` field to preauthorized and `fund_allocated `field in **patientAccount** table.
2. If money is received at registration time, then
    1. Add the amount to `received_from_govt` field in **patientAccountSummary** table. 
    1. In **patientAccount** table, set the fields `fund_status`.
3. In both the above cases
    - In **patientAccount** table, set the fields `order_number` (from pre-autherisation letter).
    - If the patient is not to cath lab section, make an entry in **KBFmainTransactions** table to transfer money to patient account. In **patientTransactions** table, make corresponding entry. Also edit **accountBalances** table
    - If the patient is to cath lab section, make an entry in **KBFmainTransactions** table to transfer money to cath lab account and also make an entry in **cathlabTransactions**. Make another entry in **cathlabTransactions** to transfer money to the patient account. In **patientTransactions** table make corresponding entry. Also, edit **accountBalances** table.

## When money is received from Govt.
1. Add new entry(row) to **KBFmainTransactions** table (following steps have to done for each patient).Also, edit **accountBalances** table
1. In `debt_of_govt` field of **patientAccountSummary** table, reduce the corresponding amount.
2. In `received_from_govt` field of **patientAccountSummary** table, add the corresponding amount. 
3. In **patientAccount** table, set the fields `order_number`, `fund_status`.

## Patient discharge
1. If the patient is in cath lab section, then
    1. In **patientTransactions** table make an entry to transfer money to Cathlab account.
    2. In **cathlabTransactions**, make two entries: 1. from Patient to cath lab 2. from Cathlab to KBF main account.
    3. In **KBFmainTransactions** make corresponding entry.
    4. Also, edit **accountBalances** table
2. If the patient is not in Cathlab section, then 
    1. In **patientTransactions** table make an entry to transfer money to KBF main account. 
    2. In **KBFmainTransactions** make corresponding entry.
    3. Also, edit **accountBalances** table.
1. In both the above cases, in `debt_to_govt` field of **patientAccountSummary** table, add the corresponding amount. 

## After returning money to govt.
1. In **KBFmainTransactions** table add entry showing the transfer of money from KBF main account to Govt.(It can be a Bulk Transfer) (Following has to be done for each patient whose money has been returned). Also, edit **accountBalances** table.
1. In `debt_to_govt` field in **patientAccountSummary** table, reduce the corresponding amount. 

## Prescription generated
1. Set the `estimated_amount` in **prescriptions** (Also set `pharmacyOrder` ,`current_pharmacy`, section, etc. in **prescriptions** Table)
2. if (Estimated amount + Min Balance) is available in Patient account then 
    1. Add the estimated amount to `blocked_amount` in **patientAccountSummary**.
    2. Set `reimbursment_only` flag to 0 in **prescriptions** Table.
3. Else If `section` is `cathlab` and other funds (other than `self`) are available then generate prescription with `fund_source` set to corresponding value
3. Else  
    1. Set `reimbursment_only` flag to 1 and `fund_source` set to `self` in **prescriptions** Table. 
## Bills verified and to be settled
1. In **patientAccountSummary** table reduce the amount in `blocked_amount` and check prescription can be closed or not. Close prescription if possible by setting the `status` field in **prescriptions**. If closing, release the blocked amount.
2. In **patientTransactions** table, add entry indicating money transfer from patient account to pharmacy/suppliers . Also edit **accountBalances** table.
3. In **patientAccountSummary**, increase `spent_amount`.
4. In **KBFmainTransactions**, add entry showing tranfer from patient account to KBF main Account. Also edit **accountBalances** table.


## Bill settling 
1. In **KBFmainTransactions** add entry showing (Bulk) Transfer Amount(corresponding to some number of bills) to Corresponding Pharmacy. Also edit **accountBalances** table 
2. Add the corresponding transaction to **pharmacyTransactions** table. Also edit **accountBalance** table to add the amount to Pharmacy account. 
3. Set the `status` field in **pharmacyBills** table to settled. 

## Reimbursement 
1. In **patientAccountSummary**, increase `spent_amount`.
2. In **patientTransactions** table, add an entry with type 'debit by reimbursement'. Purpose, Bill number should be added manually with `status` Settled. Also edit **accountBalances** table.



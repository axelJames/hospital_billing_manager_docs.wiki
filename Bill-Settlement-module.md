# Bill Settlement Module
1. we have two bills
1. Descrepancy test between stored price and bill price 
    - if bill price <= stored price 
        - approve, store approval date
        - generate list of fully approved bills per pharmacy. interval selection required. 
        - store daily report to database.
    - else
        - price update request from pharm. with effect from date 
        - list of pending descrepancies per pharmacy 
        - Approval by Supt., approval date, approval denied.
 
    - No partial settlement
         
1. Associated tasks :
      * Reduce money from patients account and credit to pharmacy's account
      * reimbursement
           - Investigation bills (ECG, Blood Tests. etc)
           - Drugs from other pharmacies
* Release the blocked amount.   (after whole prescription gets closed. = 2 pharms + reimbursements.)


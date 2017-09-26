1. Operator enters the prescription.( target : operator)
    * Auto complete for medicine names in drop down menu.
    * Edit on previous prescription.

2. Rough cost estimation (target : submit of prescription enter)
    * If current balance - rough estimate > minimum balance then 
        * make prescription available for pharmacies
        * print type1 Form
    * Else print ordinary form (type 2 form). patient can collect the reimbursement

1. Add new medicines/ update medicine prices in database (target : operator)
    * Add medicines and prices in bulk
    * Add medicines individually
    * Update prices of medicines

1. Modify 'current prescription draft' (target : on pharmacy module submit)
    * enter data (qty) from pharmacy's submit to the prescription table (separate column for each pharmacy).
    * modify 'current prescription draft' by : 
        * for each row ( medicine), new qty. = original qty - ( sum of qty.s entered by other pharmacies)
        * if qty. becomes zero (won't go -ve since check happens in pharmacy module), hide that medicine from 'current prescription draft'.
        * enter the bill number (surely present) & total amount (present).
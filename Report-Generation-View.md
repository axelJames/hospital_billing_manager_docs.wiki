

## Views
* all patients 
* per patient details
* per pharmacy details.
* Cathlab expenditure details.

## Common Document Generation Fields
For all  views per month and between two dates options should be available.  
Common parts to all reports 
* hospital header
* date of report generation
* start and end date for calculation
* footer: authorization signature / seal

## All patients
### Input fields
* From date and To date / Month
### Output fields
* Patient name
* KBF account number
* Amount spent during the period.

* Total amount spend during the period for all patients.
* Total number of patients for which the amount is spend.

## Per Patient Details
### Input fields
* From date and To date / Month 
* Patient name       
* KBF number (drop down using patient name) 
### Output fields
* Patient name       
* KBF number
* Amount 

## Per Pharmacy Details
### Input fields
* From date and To date / Month
* pharmacy
* tabs to view bills with discrepancy and without discrepancy.
    * bill number
    * bill amount

* print button for bills without discrepancy.
* forward button for sending bills with discrepancy to superintendent.

### Output fields
* bill number
* bill amount
* Total bill amount
* Number of bills

## Cathlab expenditure details
### Input fields
* From date and To date / Month
### Output fields
* Available balance
* Expenditure during these days (Show **cathlabTransaction** Table replacing Account Number with Account Holder name )
## KBF main expenditure details
### Input fields
* From date and To date / Month
### Output fields
* Available balance
* Expenditure during these days (Show **KBFmainTransaction** Table replacing Account Number with Account Holder name )

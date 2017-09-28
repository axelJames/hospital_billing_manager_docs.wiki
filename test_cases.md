## TEST CASES
#### ( Add possible test cases here. )
1. estimate < balance < bill amount : To avoid this case, Keep min account balance.
	* soln 1 : if current Balance < min Balance , patient will have to pay for the medicine. Bill amount / or part of it will be
  reimbursed to the patient depending on the remaining account balance.
	* soln 2 : When bill comes  to the operator, if condition occurs (bill amount > balance), notify so&so, take action, etc.
1. Bill amount < Balance < estimate : keep a manual overriding by the operator.

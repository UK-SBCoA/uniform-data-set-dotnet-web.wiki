This form's specifications and skip logic has changed quiet a bit from UDS version 3.

# Variables and values that END FORM HERE

Question 2 `NORMCOG = 1` leads to Questions 2a and 2b, so it is essentially the first step in a quick END FORM. Participants with normal cognition have the fewest variables.

1. Question 2a. `SCD = 0`
2. Question 2b. `SCDDXCONF = 0`
3. Question 2b. `SCDDXCONF = 1`

|   |  |   |   |   |
|----|----|----|----|----|
|NORMCOG. |=1   |.   |.   |.   |
|  |  |END FORM HERE  |  |  |
|NORMCOG  |=0  |  |  |  |

# UDS4 flow
![D1a UDS4 flow](https://github.com/user-attachments/assets/52499427-0ad4-4cd7-b39b-2953dc88a8b6)

## Questions 4 and 5 permutations

| | |
|----|----|
| If (MCICRITFUN=1 and MCICRITCLN != 1 and MCICRITIMP != 1) then IMPNOMCI must equal 0 | ![Screenshot 2025-03-20 at 11 06 03 AM](https://github.com/user-attachments/assets/e7fed377-a7af-444a-9495-551fdb9fbbe2) |





# Reference
* [NACC D1a Error Checks](https://github.com/naccdata/uniform-data-set/blob/main/forms/uds/d1a/form_d1a_ivp_error_checks_mc.csv)
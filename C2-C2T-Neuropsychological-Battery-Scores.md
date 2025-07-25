## Multilingual Naming Tests MINT

The values included in the submission error

<img width="1201" height="560" alt="Image" src="https://github.com/user-attachments/assets/a7a80ff4-3a19-40d6-8a89-d2f58e80aa35" />

<img width="985" height="582" alt="Screenshot 2025-07-25 at 9 52 36 AM" src="https://github.com/user-attachments/assets/523df502-3638-4a47-9623-bf510d2c708f" />


### MINTSCNC validation rule
> MINTSCNC validation rule:
if q16c. mintscng (mint number semantic cues given) is > 0 then q16d. mintscnc (mint correct with semantic cue) must be less than or equal to q16c. mintscng (mint number semantic cues given)

NACC is validating MINTSCNC in the submission error data as failed because 88 is not counted as an "other" variable, and is larger than MINTSCNG 

#### Steps to reproduce issue
1. Input a value of 1 for MINTSCNG
2. Input a value of 88 for MINTSCNC
3. Finalizing form will NOT produce an error with MINTSCNC when there should be one

### MINTTOTS validation rule
> MINTTOTS validation rule:
if q16a. minttots (mint total) is between 0 and 32 and q16d. mintscnc (mint correct with semantic cue) =88, then q16a. minttots must = q16b. minttotw

NACC is requiring MINTTOTS to equal MINTTOTW when MINTSCNC is 88

#### Steps to reproduce issue
1. Input a value of 32 for MINTTOTS
2. input a value of 29 for MINTTOTW
3. Input a value of 88 for MINTSCNC
4. Finalizing form will NOT produce an error when MINTTOTS does not equal MINTTOTW when there should be one

### MINTPCNC validation rule

> If MINTPCNG >0 then MINTPCNC should be <= MINTPCNG

Functions similarly to the MINTSCNC validation rule with different input targets. There is currently no validation for MINTPCNC to be <= MINTPCNG when MINTPCNG is > 0


## To do
- [ ] Adjust the MINTSCNC validation rule
  - [ ] Allow 88 to be counted out of the validation range
  - [ ] Adjust validation to check if MINTSCNG is >= 1 before validating
- [ ] Implement the MINTTOTS validation rule
- [ ] Implement the MINTPCNG validation rule 


# Should be addressed before work on card can be done

There is an issue I spoke about with Josh that may be worth discussing further

### Ambiguity for MINTSCNC and MINTPCNC values

<img width="990" height="300" alt="Image" src="https://github.com/user-attachments/assets/68945f06-7588-42ed-8816-4b270ebc340a" />


## MINTSCNC ambiguity 
Right now, NACC validation rules are expecting 16d to be either 88 or 0 when 16c is 0. RIght now there is no reference in the NACC documentation as to when 16d should be 0 or 88, and the data shows these values used interchangeably in our database.

The issue here is that putting 88 activates further validation and forces values, so there are implications for putting 88 that 0 does not have.
> IF Q16a. MINTTOTS (MINT total) is between 0 and 32 and Q16d. MINTSCNC (MINT correct with semantic cue) =88, then Q16a. MINTTOTS must = Q16b. MINTTOTW

Josh and Justin have discussed this issue before. They agree that they are unsure when 0 or 88 should be used over one another when 16c is 0. They've agreed that it makes sense for 16d to have to be 88 when 16c is 0, but that is not what NACC has listed in validation. Josh reached out to NACC for further information. 

In our database 16d is both 0 and 88 between different finalized forms when 16c is 0. There does not seem to be any further context as to why one is chosen over the other from the data end or the documentation.

## 16d and 16f validation assumption
There are no rules that state that MINTSCNC cannot be higher than MINTSCNG when MINTSCNG is 0. Should we assume this to be the case, or follow only what is stated in the rules? 

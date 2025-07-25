## Multilingual Naming Tests MINT

The values included in the submission error

<img width="1201" height="560" alt="Image" src="https://github.com/user-attachments/assets/a7a80ff4-3a19-40d6-8a89-d2f58e80aa35" />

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

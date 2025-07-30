# MINT validation rules

<img width="780" height="1072" alt="Drawing 2" src="https://github.com/user-attachments/assets/5faf1459-dd26-4df0-b2dc-83fcd05bdf8e" />

### MINTSCNC validation rule
> MINTSCNC validation rule:
if q16c. mintscng (mint number semantic cues given) is > 0 then q16d. mintscnc (mint correct with semantic cue) must be less than or equal to q16c. mintscng (mint number semantic cues given)

### MINTTOTS validation rule
> MINTTOTS validation rule:
if q16a. minttots (mint total) is between 0 and 32 and q16d. mintscnc (mint correct with semantic cue) =88, then q16a. minttots must = q16b. minttotw

### MINTPCNC validation rule

> If MINTPCNG >0 then MINTPCNC should be <= MINTPCNG

Functions similarly to the MINTSCNC validation rule with different input targets. There is currently no validation for MINTPCNC to be <= MINTPCNG when MINTPCNG is > 0
# Example Scenario 1 : Single User WITHOUT certificate credentials 

**Scenario**: Individual user orders a USB drive, but not the final assessment credentials.  At a later date, user buys certificate credentials, then proceeds to take the final assessment.  User fails on first attempt. On a second attempt, user passes.

**Summary of steps**:
1) Adminstrator: Create license key in database, with 5 (?) seats. See ["Create New License"](https://github.com/intvenlab/WELCOMM-doc/wiki/1---Create-new-license)
2) Administrator: Ship USB, along with installation guide including a **printed license key**.  
3) User: installs software and creates account using license key.  This user account will show up in the database, and the license key entry will be updated with the number of seats used.  [IF USER OFFLINE: will not be uploaded initially.  To do: confirm that upon connecting later it does.] [IF USER NEVER ONLINE: can still register for final; will enter as #5 below but without course username.]
4) User: completes course and decides to take the final assessment.  User emails malariamicroscopycourse@amref.org. 
 Somebody (who?) sends the link to register for the final assessment.  User registers and pays for final assessment on Amref website.  (To do: Amref needs to set this up.)
5) Administrator: Create credentials for this user, based on their email address.  Confirm full name correct.  If user in DB, create credentials associated with this user; see ["Add certificate credentials to an existing user"](https://github.com/intvenlab/WELCOMM-doc/wiki/2c-Add-certificate-credentials-to-an-existing-user). 
Otherwise, create a new Certificate User; see ["Create a certificate user with credentials"](https://github.com/intvenlab/WELCOMM-doc/wiki/2a-Create-a-certificate-user-with-credentials).
6) Administrator: Manually email/send certificate credentials for this user. 
7) User: submits final assessment results online. Score is automatically generated; assume in this case it is too low to receive certificate.
8) Administrator: Check score on server.  Because too low, email user letting them know it is too low and that they can try again.
9) User: submits final assessment results online.  Score is automatically generated, and this time is high enough to receive certificate.
10) Administrator: Check score on server.  High enough, so create certificate for user and email or print and send.  See ["Create a certificate"](https://github.com/intvenlab/WELCOMM-doc/wiki/5.-Create-a-certificate)

Alternate 1: User sends answer codes via email or other method, rather than online.  In this case, administrator must enter “Get Score” on DB using these codes. See ["How to verify score from final assessment keys provided"](https://github.com/intvenlab/WELCOMM-doc/wiki/4-How-to-verify-score-from-final-assessment-keys-provided).

Alternate 2: User notifies that he/she does NOT have internet access where the course will be used.  In this case, we need to pre-load a license key onto the USB drive. NOT CURRENTLY ENABLED ON FIRST 200 USB DRIVES!  See ["How to pre load valid licenses into a PARTICULAR USB"](https://github.com/intvenlab/WELCOMM-doc/wiki/6.-How-to-pre-load-valid-licenses-into-a-PARTICULAR-USB).

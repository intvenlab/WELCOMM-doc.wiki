8. Example Scenario 2: Multiple Users WITH certificate credentials 

**Scenario**: An organization orders 20 USB drives along with 20 sets of credentials for taking the final assessment.

To work through this scenario:
1) Administrator: Generate License keys.  This could either be 20 license keys (each with 5 seats) or a single license key with, e.g. 50-100 seats.  See ["Create New License"](https://github.com/intvenlab/WELCOMM-doc/wiki/1---Create-new-license)
2) Administrator: Generate Users with Certification Credentials. If the user email addresses are known, they can be used, but more likely generic accounts will need to be created. See ["Bulk create certificate user credentials"](https://github.com/intvenlab/WELCOMM-doc/wiki/2b---Bulk-create-certificate-user-credentials)
3) Administrator: Ship USBs, along with installation guides including a **printed license key(s) and Certification Credentials**.  
4) Users: install software and create accounts using license key(s).  This user accounts will show up in the database, and the license key entry will be updated with the number of seats used.  
5) Users: As users complete the final assessment, they will upload their results.  (To Do: How do we verify which user was assigned which Certification Credentials?).
6) Administrator: Check score on server.  If too low, email user letting them know it is too low and that they can try again. If high enough, create certificate for user and email or print and send.  See ["Create a certificate"](https://github.com/intvenlab/WELCOMM-doc/wiki/5.-Create-a-certificate)

Alternate 1: User sends answer codes via email or other method, rather than online.  In this case, administrator must enter “Get Score” on DB using these codes. See ["How to verify score from final assessment keys provided"](https://github.com/intvenlab/WELCOMM-doc/wiki/4-How-to-verify-score-from-final-assessment-keys-provided).

Alternate 2: User notifies that he/she does NOT have internet access where the course will be used.  In this case, we need to pre-load a license key onto the USB drive. NOT CURRENTLY ENABLED ON FIRST 200 USB DRIVES!  See ["How to pre load valid licenses into a PARTICULAR USB"](https://github.com/intvenlab/WELCOMM-doc/wiki/6.-How-to-pre-load-valid-licenses-into-a-PARTICULAR-USB).

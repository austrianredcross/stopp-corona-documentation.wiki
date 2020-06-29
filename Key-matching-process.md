# **Work In Progress**

# Process of matching diagnosis keys against collected rolling proximity identifiers

## Types of diagnosis keys
The Stopp Corona app processes two different kinds of diagnosis keys:
* *green* keys: not infected - The user reported a *red* or *yellow* infection state earlier but now revoked it.
* *yellow* keys: probably infected - The user has completed the symptoms questionnaire and was found to show symptoms of 
a COVID-19 infection.
* *red* keys: infected - The user was diagnosed by a physician with COVID-19.

When reporting as probably infected (*yellow*), the user is asked to consult a physician immediately and to either 
revoke his reporting if tested negative or to update his reporting to *red* if tested positive.

When informed of a yellow exposure, a user is asked to stay in isolation for 7 days. If the reporter revokes his 
*yellow* reporting, the user is informed that he can end his isolation immediately.
The motivation behind this behavior is to close the gap between onset of symptoms and availability of test results to 
break the infection cycle as early as possible while at the same time avoiding any unnecessary isolation. 

When reporting as infected (*red*), the user has two days to revoke his report only in case it was issued accidentally.

When informed of a red exposure, the user is asked to stay in isolation for 14 days. If the report happened 
accidentally, and the *red* key gets revoked, the user is informed that he can end his isolation immediately.

## Objective of the key matching process
The design goal of the key matching process is to issue warnings to the user about relevant exposure events as fast as 
possible and to revoke these warnings as fast as possible where needed. 

## Privacy related limitations of the Google/Apple Exposure Notification Framework (GAEN)
The GAEN framework comes with two limitations which are designed to protect the user's privacy.
1) An app can request matching of diagnosis keys only 20 times (Google) or for 15 different batch files (Apple) per day.
2) `getExposureInformation()` will issue a notification to the user every time it is called:

![getExposureInformation Notification Screenshot](images/Notification_getExposureInformation.png "getExposureInformation Notification")

The process of matching diagnosis keys must therefore:
 - Avoid excessive calls to the key matching entry points `provideDiagnosisKeys()` (Google) and `detectExposures()`
 (Apple) to not exhaust the available calls early on a day.
 - Avoid confusing the user with the Notifications issued by calls to `getExposureInformation()` unless it is known 
 that exposures for a single day add up to the warning limit (e.g. 15 min, 2 m).
 
## Revocation handling
When uploading to the server, the TEK is uploaded with it's 'color' (*red*/*yellow*)

When the diagnosis state is later updated by the user (e.g. *yellow*->*red*, *yellow*->*green*) the key is uploaded 
again with the new 'color'. The server then updates the color of that key.

Whenever a TEK is reported to the server, it is uploaded with a random UUID as password. For the first upload the 
reporting app will generate and store the random uuid. Later updates to a TEK can only be uploaded with the same uuid.
This prevents malicious users from updating already published TEKs.

To avoid storing TEKs in the app outside the GAEN framework the stored passwords are referenced by 
`rollingStartIntervalNumber` of their TEKs.

## Batches provided by the server
The server provides the following batches to the app:
* Full14DayBatch: Full batch with all *red* TEKs that were valid during the past 14 days and all *yellow* TEKs that were 
valid during the past 7 days.  
* Full7DayBatch: Full batch with all *red* and all *yellow* TEKs that were valid during the past 7 days.
* DailyBatches`: Daily batches for each of the last 7 days with all *red* and all *yellow* TEKs that were valid on that 
day.

All batches are assembled once an hour to reflect updates of the TEK's colors.

*Green* TEKs are not part of the batches.

## Matching process
To avoid excessiv notifications from getExposureInformation for users that are not at risk, the apps implement different 
processes depending on the user's current warning state.
Both processes process new batches every hour in the time between 7:30am and 9:30pm. 

### No current active warning
**This process is not currently implemented on Android. Android always uses the *With current active warnings* process 
due to a bug in Google's framework**  

1) When there is no currently active warning the app starts by downloading the *Full7DayBatch* and all 7 *DailyBatches*. 
It only continues if all files download successfully to avoid wasting the matching quota in case the process cannot 
complete. 
2) It then gets the `exposureSummary` of the *Full7DayBatch* to abort if the sum of all exposures over the last 7 days 
is below the daily exposure threshold. This should be the common case. Otherwise, the app processes the *DailyBatches*
starting with yesterday's batch.
3) It gets the `exposureSummary`of the *DailyBatch* to find out if exposures sum up above the daily exposure threshold. 
Processing continues at step 3 with the next *DailyBatch* if exposures were below the exposure threshold for 
that day. 
4) If exposures were above the exposure threshold for that day it is clear a warning will be issued to the 
user. So the app can call `getExposureInformation` without confusing the user with the notification triggered by that 
call.
5) *Red* exposures are then extracted from the result of the `getExposureInformation` call and summed up. If the sum is 
above the daily exposure threshold a *red* warning is stored for that day, and the process terminates.
6) Otherwise, the day is considered *yellow*. If this is the first *yellow* day a yellow warning is stored for that day.
7) The process continues with the next *DailyBatch* at step 3 until all batches are processed.

If the process aborts for any reason the reported warnings are not updated.

If the process terminates successfully all previously reported warnings are cleared and replaced by the potentially 
found new warnings.

### With current active warnings
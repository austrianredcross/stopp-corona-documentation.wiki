# General
Stopp Corona is build on top the Google/Apple Exposure Notification Framework.

Risk is calculated by the framework and can be adjusted through parameters. 

Google and Apple implement the same risk calculation algorithms. Apple's Documentation is mentioned here as reference: [ENExposureConfiguration](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration)

# Parameters
Parameters for risk calculation are compiled into the apps and updated (if possible) at app start from a backend.

## Transmission Risk

This parameter is not used for risk calculation and has a constant weight of 1.

| Index  | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|--------|---|---|---|---|---|---|---|---|
| Weight | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

Transmission risk is used to mark different diagnosis types:

2 -> RED

5 -> YELLOW

6 -> GREEN

See below for handling of different diagnosis types.

## Duration Risk

This parameter is used to map an increased risk to longer exposure durations:

| Index  | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|--------|---|---|---|---|---|---|---|---|
| Weight | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

## Days Risk

This parameter is not used for risk calculation and has a constant weight of 1.

| Index  | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|--------|---|---|---|---|---|---|---|---|
| Weight | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

## Attenuation Risk

This parameter is used to map an increased risk to lower bluetooth signal attenuation:

| Index  | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|--------|---|---|---|---|---|---|---|---|
| Weight | 0 | 1 | 2 | 2 | 8 | 8 | 8 | 8 |

## MinimumRiskScore

The [`minimumRiskScore`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3583692-minimumriskscore) filters irrelevant exposure events.
Stopp corona adds all expusre events. Therefore the `minimumRiskScore is 1.

## DailyRiskThreshold

`dailyRiskThreshold` is used by Stopp Corona to estimate if the all exposures of a single day have posed a risk of infection with the COVID-19 virus.

If the sum of all risks, as calculated by the Google/Apple framework, are above or equal to `dailyRiskThreshold` the user is warned of potential infection.

`dailyRiskThreshold` = 7

# RED and YELLOW exposures

Exposures to people which have a diagnosis of COVID-19 infection are considered RED.

Exposures to people which are potentially COVID-19 positive due to a symptom questionnaire are considered YELLOW.

# Quarantine

To calculate a quarantine Stopp Corona takes the weighted risk, as calculated by the Google/Apple Framework, of the exposures for each of the last 14 days.

* If all RED exposures for a day add up to a risk above `dailyRiskThreshold` the day is considered RED.
* If all RED+YELLOW exposures for a day add up to a risk above `dailyRiskThreshold` the day is considered YELLOW.
* Otherwise the day is considered GREEN.

For each RED or YELLOW day, a quarantine end date is calculated:
* RED -> day of exposure + 14 days
* YELLOW -> day of exposure + 7 days

Looking at all days, the latest quarantine end date is reported to the user.

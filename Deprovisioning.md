#Introduction
Deprovisioning removes users from the OpenConext platform after a configurable period of time.

The deprovisioning will happen in a number of steps:
1. Two warning emails are sent to a user upon being inactive for a configurable period of time (if enabled)
1. Two warning emails are sent to the team members of all the uses' groups where this user is the ONLY admin (if enabled)
1. The actual deprovisioning of the user upon being inactive for a configurable period of time
Be
ing inactive means that the user has not logged in.

When the deprovisioning takes place, the user will be removed from:

- Engine LDAP
- Engine user consent
- User OAuth consent given in Shindig
- Any groups (in Grouper) (s)he is a member of (also if he is the ONLY admin!!)

#Configuration in Engine
In order to configure deprovisioning a number of properties must be set. These properties are explained below.

These are the settings for the cron job

## Properties Section Deprovisioning
```
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;;;;;;;;;;;;;;; CRONJOB SETTINGS ;;;;;;;;;;;;;;;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
 
; The time after which a user is deprovisioned
cron.deprovision.idleTime = "6 months"
 
; Warning time settings
cron.deprovision.firstWarningTime = "4 weeks" ; Period before the idleTime
cron.deprovision.secondWarningTime = "2 weeks" ; Period before the idleTime
 
cron.deprovision.sendGroupMemberWarning = true ; do we send mails to teammembers who are about to loose their only admin
cron.deprovision.sendDeprovisionWarning = true ; do we send mails as warnings
```

## Description of properties

| Property | Description | Possible Values |
| -------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| cron.deprovision.idleTime | The time after which a user is deprovisioned.  The moment when the user (and/or his group members) gets his first warning email. | Enter the time in written language, e.g. ?'2 days', '3 weeks' or '1 year' |
| cron.deprovision.firstWarningTime | The moment when the user (and/or his group members) gets his first warning email. The value specified is subtracted from the cron.deprovision.idleTime. | Enter the time in written language, e.g. ?'2 days', '3 weeks' or '1 year'. ** NB. ** The value cannot be larger then or equal to the cron.deprovision.idleTime.  |
| cron.deprovision.secondWarningTime | The moment when the user (and/or his group members) gets his second warning email. The value specified is subtracted from the idleTime. | Enter the time in written language, e.g. ?'2 days', '3 weeks' or '1 year'. ** NB.** The value cannot be larger then or equal to the cron.deprovision.firstWarningTime. |
| cron.deprovision.sendGroupMemberWarning | Send the warning emails to the team members for which the inactive user is their ONLY admin. | true / false |
| cron.deprovision.sendDeprovisionWarning | Send the warning emails to the inactive user who is going to be deprovisioned. | true / false |

## Cronjob Configuration
To actually run the deprovisioning, a cron job needs to be setup. Configure the cron job using curl. The endpoint is: https://engine-internal.(dev/test/acc/prod).OpenConext.nl/cron/deprovision.

Let the cron job run every day once.

## Configuring the warning emails
The warning email texts can be configured from the management environment.

The text between the brackets is replaced with variables provided through Engine.

| variable | meaning |
| ----- | ----- |
| user | The users' name |
| deprovision_time | The date when the user deprovisioning will happen |
| groups | The users' groups |
| onlyAdminGroups | The groups where this user is the only admin |

## Introduction

DARE reads information, like your CWID, password, and list of courses, through configuration files located in `configs`.
All configuration files are to be placed in this folder, which should be located in the same directory as the
executable.

## Multiple Instances

DARE is able to read multiple configuration files and run them at the same time. 
This is especially useful if you are enrolled at both Foothill and De Anza, 
since you will likely be registering on the same day and/or will be watching for waitlist spots at both schools.

All configuration files you wish to load must go in the `configs` folder. 
Ensure all files have the `.txt` file extension, or they will not be read.

If, for some reason, you have a large number of configuration files (around 6 or more), 
it is likely you will run into HTTP 429 (Too Many Requests) errors at startup due to the flood of requests. 
It should go away after a few seconds and should not have any impact on the execution of the rest of the program.

## Fields
Wherever you see type "String," make sure you wrap it in double quotes.
For example, for the `username` field, you would put `"20600000"` rather than just `20600000`.
Similarly, CRNs would be `"47392"` instead of just `47392`.

An array is a collection of items separated by commas and wrapped in brackets. For example, an array of CRN strings
would look like `["40283", "29384", "29183"]`.

A boolean is a value of `true` or `false`.

Any fields marked as not required are not required to show up in the configuration file. If those settings are not
found, they will be set to a default value (or nothing when it comes to backup and drop CRNs).

### Login

| Field      | Required? | Type   | Description                |
|------------|-----------|--------|----------------------------|
| `username` | Yes       | String | Your Campus-Wide ID (CWID) |
| `password` | Yes       | String | Your MyPortal password     |


***

### Term
| Field  | Required? | Type   | Description                   | Format Example    |
|--------|-----------|--------|-------------------------------|-------------------|
| `term` | Yes       | String | The current registration term | 2025 Fall De Anza |

***

### Settings

| Field                    | Required? | Type    | Description                                                                                                                 | Allowed Values    | Default |
|--------------------------|-----------|---------|-----------------------------------------------------------------------------------------------------------------------------|-------------------|---------|
| `automatically_waitlist` | No        | Boolean | If a course's main roster is full but the waitlist is open, waitlist for the course                                         | `true` or `false` | true    |
| `console_display_cwid`   | No        | Boolean | Display CWID before every line of console output                                                                            | `true` or `false` | true    |
| `enable_logging`         | No        | Boolean | Save log files to disk                                                                                                      | `true` or `false` | true    |
| `watch_for_open_seats`   | No        | Boolean | If any courses are completely full at registration time, continue to watch for open seats and register if any are available | `true` or `false` | true    |

***

### Notifications

| Field                        | Required? | Type    | Description                                                               | Default |
|------------------------------|-----------|---------|---------------------------------------------------------------------------|---------|
| `enable_notifications`       | No        | Boolean | Send success/failure notifications via Discord webhook                    | true    |
| `discord_webhook`            | No        | String  | Your Discord webhook URL. If none provided, no notifications will be sent | —       |
| `send_failure_notifications` | No        | Boolean | Notify you if the program encounters an error (both fatal and non-fatal)  | true    |

***

### Course

You may repeat the `[Course]` block as many times as you would like.

| Field                   | Required? | Type            | Description                                                                                                                                                                         | Default | Example            |
|-------------------------|-----------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|--------------------|
| `primary`               | Yes       | String          | The five-digit CRN you want to register (or waitlist) first                                                                                                                         | N/A     | "30937"            |
| `backups`               | No        | Array of String | Comma-separated list of alternate CRNs to try if the primary is full. These are checked in the order they are listed. Leave blank or omit if you have no backups                    | N/A     | ["30835", "31350"] |
| `drop_on_open`          | No        | String          | CRN of a course you are currently registered in that you want to drop if another course opens (in both primary and backups)                                                         | N/A     | "30939"            |
| `prioritize_open_seats` | No        | Boolean         | Register for the course that is the most open (out of primary and backups). Prioritizes fully open courses, then waitlisted courses with the least number of people on the waitlist | false   | true               |

Exercise caution when using the `drop_on_open` feature. If a course opens up (regardless of Open or Waitlist status),
the program will drop the course at the same time it attempts to register.

If registration is unsuccessful for any reason, including a course being restricted to certain groups, you not meeting
the prerequisites, or another student simply beat you to it, then the course will still be dropped and you will not have
registered for the new one.

It is only recommended to use the feature if you are fine with dropping the course anyway or if it is still open.

As this feature will likely be used when you are watching for waitlist seats, keep in mind that you will be trading your
current spot for the last spot on the waitlist. This is fine earlier in the registration period as some people may drop,
but can be risky later, especially if the instructor does not typically give out add codes.

***

## Example Configuration File

```
[Login]
username = "12345678"
password = "super_secret_password_123"

[Term]
term = "2025 Fall De Anza"

[Settings]
automatically_waitlist = true
console_display_cwid = true
enable_logging = true
watch_for_open_seats = true

[Notifications]
enable_notifications = true
discord_webhook = "https://discord.com/api/webhooks/"
send_failure_notifications = true

[[Course]]
primary = "28777"
backups = ["27488"]
drop_on_open = "26235"
prioritize_open_seats = true

[[Course]]
primary = "27470"

[[Course]]
primary = "12345"
```
Fleximportplugin already comes with a Stud.IP-cronjob installed and set up. For all processes you can define if that specific process should be triggered by this Stud.IP-cronjob or not.

## Error-Reporting from cronjobs

If you want to receive errorsreports from the cronjob via email, you can define the config-variable `REPORT_CRONJOB_ERRORS` with a list of emails. This list might be separated by comma, semicolons or just white-space like the space-key. All email-adresses will receive a report of errors.
## Workflow
- Enable mails notification with text type in Jira
- Config notification schemas for current project (assign email only for open ticket)
- create dynamics field in OTRS
- Add filter for email fetching in OTRS/Admin/Edit PostMaster Filter. Using regex to parse and assign to dynamic field.
- Crontab (nodeJS) find last finished tickets and push to SCB Jira through API. Using Jira transition ID from JIRA workflows: `https://jira.atlassian.dinovative.com/secure/admin/workflows/ViewWorkflowSteps.jspa?workflowMode=draft&workflowName=Ticket+Flow+V2.4&project=10000`



## Server site

OTRS Admin
```
url: http://192.168.1.12/otrs/index.pl
user: khoa.dinh
pass: Dino1234
```

OTRS Server
```
IP: 192.168.1.12
user: dinosysadmin
pass: 1234Dino
```

OTRS Database
```
IP: 192.168.1.12
user: root
pass: 1234Dino
```

Mail Box
```
url: https://mail.chocasaigon.com:8082
user: support
pass: 1234D!no
```




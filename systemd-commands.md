Some commands to review and disable background services from autostarting and running in the background:

```
sudo systemctl --type service --state running #gives a proper list of services which are currently running
systemctl stop some-service
systemctl disable some-service
```
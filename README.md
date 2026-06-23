# Jenkins-Port-Change

### Step 0: Create directory
```bash
sudo mkdir -p /etc/systemd/system/jenkins.service.d/
```

### Step 1 : Verify if any `overide.conf` file exits

```bash
sudo ls /etc/systemd/system/jenkins.service.d/override.conf
sudo nano /etc/systemd/system/jenkins.service.d/override.conf
```

Make it look like this:

```ini
[Service]
Environment="JAVA_OPTS=-Djava.awt.headless=true -Dmail.smtp.starttls.enable=true -Dmail.smtp.starttls.required=true -Dmail.smtp.connectiontimeout=10000 -Dmail.smtp.timeout=10000"
Environment="JENKINS_PORT=8085"
```

### Step2: Fix `/etc/default/jenkins`
```bash
sudo nano /etc/default/jenkins
```

Change:
```ini
HTTP_PORT=8085
```

### Step 3: Verify is 8085 is Free
```bash
sudo ss -tlnp | grep 8085
```


### Step 4: Reload and Restart

```bash
sudo systemctl daemon-reload
sudo systemctl restart jenkins
sudo systemctl status jenkins
```

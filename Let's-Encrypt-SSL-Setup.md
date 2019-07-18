
## Table of Contents
1. [Installing Nginx](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#installing-nginx)
2. [Basic Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#basic-configurations)
3. [Mime-Type Definitions](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#mime-type-definitions)
4. [Proxy Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#proxy-configurations)
5. [SSL Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#ssl-configurations)
6. [Static Header Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#static-header-configurations)
7. [Gzip Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#gzip-configurations)


***


Follow these steps to set up a free **Let's Encrypt** SSL on an **Ubuntu 16+** server:

1. Install *Certbot*.
      ```diff
      $ wget https://dl.eff.org/certbot-auto
      ```

2. Make it executable.
      ```diff
      $ chmod a+x ~/certbot-auto
      ```

3. Create a *Let's Encrypt* config file
      ```diff
      $  sudo vi /etc/letsencrypt/configs/example.com.conf
      ```

4. Press <kbd>i</kbd> to enter *edit* mode.

5. Paste contents of [letsencrypt.conf](https://raw.githubusercontent.com/amitschandillia/proost/master/.documentation/configs/letsencrypt.conf) (substitute appropriate values for domain names).

6. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *exit*.

7. Run *Cerbot*.
      ```diff
      $ ~/certbot-auto
      ```

8. Kill any running server on *port 80*.
      ```diff
      $ sudo systemctl stop nginx
      ```

9. Generate certificates (substitute appropriate values for domain names).
      ```diff
      $ ~/certbot-auto certonly --standalone -d schandillia.com -d www.schandillia.com -d blog.schandillia.com
      ```

10. Update *Ubuntu*.
      ```diff
      $ sudo apt update && sudo apt upgrade -y
      ```

### Test If Auto-Renewal Is Working

1. Stop *Nginx*.
      ```diff
      $ sudo systemctl stop nginx
      ```

2. Run test script.
      ```diff
      $ sudo ~/certbot-auto renew --dry-run
      ```

3. Start *Nginx*.
      ```diff
      $ sudo systemctl start nginx
      ```

### Manually Renew SSL

1. Stop *Nginx*.
      ```diff
      $ sudo systemctl stop nginx
      ```

2. Run renewal script (substitute appropriate values for domain names).
      ```diff
      $ ~/certbot-auto certonly --standalone -d schandillia.com -d www.schandillia.com
      ```

3. Start *Nginx*.
      ```diff
      $ sudo systemctl start nginx
      ```

### letsencrypt.conf

```
# domains to retrieve certificate
domains = schandillia.com www.schandillia.com blog.schandillia.com dev.schandillia.com blog.dev.schandillia.com # e.g., schandillia.com

# increase key size
rsa-key-size = 4096

# the CA endpoint server
server = https://acme-v01.api.letsencrypt.org/directory

# the email to receive renewal reminders, IIRC
email = amdroid666@gmail.com # e.g., amdroid666@gmail.com

# turn off the ncurses UI, we want this to be run as a cronjob
text = True
```
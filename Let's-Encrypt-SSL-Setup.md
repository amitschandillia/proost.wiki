
## Table of Contents
1. [Installing Certbot](https://github.com/amitschandillia/proost/wiki/Let's-Encrypt-SSL-Setup#installing-certbot)
2. [Let’s Encrypt Configuration](https://github.com/amitschandillia/proost/wiki/Let's-Encrypt-SSL-Setup#lets-encrypt-configuration)
3. [Executing Certbot](https://github.com/amitschandillia/proost/wiki/Let's-Encrypt-SSL-Setup#executing-certbot)
4. [Auto-Renewal Test](https://github.com/amitschandillia/proost/wiki/Let's-Encrypt-SSL-Setup#auto-renewal-test)
5. [Manual Renewal of SSL](https://github.com/amitschandillia/proost/wiki/Let's-Encrypt-SSL-Setup#manual-renewal-of-ssl)

***


Follow these steps to set up a free **Let's Encrypt** SSL on an **Ubuntu 16+** server:

### Installing Certbot

1. Install *Certbot*.
      ```diff
      $ cd ~; wget https://dl.eff.org/certbot-auto
      ```

2. Make it executable.
      ```diff
      $ chmod a+x ~/certbot-auto
      ```

### Let's Encrypt Configuration

3. Create a *Let's Encrypt* config file
      ```diff
      $  sudo mkdir -p /etc/letsencrypt/configs; sudo vi /etc/letsencrypt/configs/example.com.conf
      ```

4. Press <kbd>i</kbd> to enter *edit* mode.

5. Paste contents of [letsencrypt.conf](https://raw.githubusercontent.com/amitschandillia/proost/master/.documentation/configs/letsencrypt.conf) (substitute appropriate values for domain names).

6. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *exit*.

### Executing Certbot

7. Run *Cerbot*.
      ```diff
      $ ~/certbot-auto -y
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

### Auto-Renewal Test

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

### Manual Renewal of SSL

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
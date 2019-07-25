## Table of Contents
 1. [Install and Test Basic Nginx](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#install-and-test-basic-nginx)
 2. [Set up Let's Encrypt](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#set-up-lets-encrypt)
 3. [Set up Nginx with Additional Configs](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#set-up-nginx-with-additional-configs)
	1. [Generate dhparam File](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#generate-dhparam-file)
	2. [Add Mime-Type Definitions](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#add-mime-type-definitions)
	3. [Add Proxy Configurations](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#add-proxy-configurations)
	4. [Add SSL Configurations](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#add-ssl-configurations)
	5. [Add Static Header Configurations](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#add-static-header-configurations)
	6. [Edit Gzip Configurations](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#edit-gzip-configurations)
 4. [Additional Actions for Let's Encrypt](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#additional-actions-for-lets-encrypt)
		 1. [Test Auto-Renewal](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#test-auto-renewal)
		 2. [Renew SSL Manually](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#renew-ssl-manually)
***
## Install and Test Basic Nginx

 1. Remove existing *Nginx* installation, if any.
      ```diff
      $ sudo apt purge nginx nginx-common
      ```
      
 2. Remove existing configs, if any.
      ```diff
      $ rm -rf /etc/nginx
      ```

3. Update *Ubuntu*.
      ```diff
      $ sudo apt update && sudo apt upgrade -y
      ```

4. Install *Nginx*.
      ```diff
      $ sudo apt install nginx -y
      ```
6. Start *Nginx*.
      ```diff
      $ sudo systemctl start nginx
      ```

7. Enable *Nginx* to automatically run on startup.
      ```diff
      $ sudo systemctl enable nginx
      ```

8. Visit the server's public IP address in a browser. It should return a *# 502 Bad Gateway* error.

## Set up Let's Encrypt
1. Install *Certbot*.
      ```diff
      $ cd ~; wget https://dl.eff.org/certbot-auto
      ```

2. Kill any running server on  _port 80_.
      ```diff
      $ sudo systemctl stop nginx
      ```

2. Make it executable.
      ```diff
      $ chmod a+x ~/certbot-auto
      ```

3. Create a *Let's Encrypt* config file
      ```diff
      $  sudo mkdir -p /etc/letsencrypt/configs; sudo vi /etc/letsencrypt/configs/example.com.conf
      ```

4. Press <kbd>i</kbd> to enter *edit* mode.

5. Paste contents of [letsencrypt.conf](https://raw.githubusercontent.com/amitschandillia/proost/master/.documentation/configs/letsencrypt.conf) (substitute appropriate values for domain names).

8. Kill any running server on *port 80*.
      ```diff
      $ sudo systemctl stop nginx
      ```

9. Generate certificates (substitute appropriate values for domain names).
      ```diff
      $ ~/certbot-auto certonly --standalone -d schandillia.com -d www.schandillia.com -d dev.schandillia.com
      ```

10. Update *Ubuntu*.
      ```diff
      $ sudo apt update && sudo apt upgrade -y
      ```

## Set up Nginx with Additional Configs

### Generate dhparam File

1. Generate *Diffie-Hellman key-exchange* parameters with OpenSSL. This will take a long while to finish (around 27 minutes on a *t2.micro* EC2 instance).
	```diff
      $ cd /etc/ssl/certs; sudo openssl dhparam -out dhparam.pem 4096
      ``` 

8. Remove and add *default* file to *sites-available*.
      ```diff
      $ sudo rm /etc/nginx/sites-available/default && sudo vi /etc/nginx/sites-available/default
      ```

11. Press <kbd>i</kbd> to enter *edit* mode.

12. Paste contents of [default.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/default.conf) (substitute appropriate values for domain names).

13. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

14. Create `snippets` folder.
      ```diff
      $ sudo mkdir /etc/nginx/sites-available/snippets
      ```

### Add Mime-Type Definitions

13. Create a *mime.types* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/mime.types
      ```

14. Press <kbd>i</kbd> to enter *edit* mode.

15. Paste contents of [mime.types](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/mime.types).

16. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### Add Proxy Configurations

17. Create a *proxy.conf* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/proxy.conf
      ```

18. Press <kbd>i</kbd> to enter *edit* mode.

19. Paste contents of [proxy.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/proxy.conf).

20. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### Add SSL Configurations

21. Create an *ssl-config.conf* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/ssl-config.conf
      ```

22. Press <kbd>i</kbd> to enter *edit* mode.

23. Paste contents of [ssl-config.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/ssl-config.conf).

24. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### Add Static Header Configurations

25. Create a *static-config.conf* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/static-config.conf
      ```

26. Press <kbd>i</kbd> to enter *edit* mode.

27. Paste contents of [static-config.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/static-config.conf).

28. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### Edit Gzip Configurations

29. Open *nginx.conf* for edit.
      ```diff
      $ sudo vi /etc/nginx/nginx.conf
      ```

30. Press <kbd>i</kbd> to enter *edit* mode.

31. Find the `gzip` settings section, which looks like this:
      ```diff
      ##
      # Gzip Settings
      ##
      ```
   
32. Uncomment all `gzip` directives and add a couple (new lines to be added: `gzip_disable "msie6";` and `gzip_min_length 256;`) so the final snippet looks like this:
      ```diff
      ##
      # Gzip Settings
      ##
      gzip on;
      gzip_disable "msie6";
       
      gzip_vary on;
      gzip_proxied any;
      gzip_comp_level 6;
      gzip_buffers 16 8k;
      gzip_http_version 1.1;
      gzip_min_length 256;
      gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
      ```

33. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

34. Update *Ubuntu*.
      ```diff
      $ sudo apt update && sudo apt upgrade -y
      ```

34. Start *Nginx*.
      ```diff
      $ sudo systemctl start nginx
      ```

35. Test gzip compression with `curl`.
      ```diff
      $ curl -H "Accept-Encoding: gzip" -I http://localhost/test.css
      ```
      If the output features `Content-Encoding: gzip`, the resource is being compressed.

36. Visit all domains and subdomains in a browser. All *http* should redirect to *https* and a *# 502 Bad Gateway* error should be returned against each.

## Additional Actions for Let's Encrypt

### Test Auto-Renewal

1. Update *Ubuntu*.
      ```diff
      $ sudo apt update && sudo apt upgrade -y
      ```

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

### Renew SSL Manually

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
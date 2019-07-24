
## Table of Contents
1. [Installing Nginx](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#installing-nginx)
2. [Basic Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#basic-configurations)
3. [Mime-Type Definitions](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#mime-type-definitions)
4. [Proxy Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#proxy-configurations)
5. [SSL Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#ssl-configurations)
6. [Static Header Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#static-header-configurations)
7. [Gzip Configurations](https://github.com/amitschandillia/proost/wiki/Nginx-Setup#gzip-configurations)


***


Follow these steps to set up **Nginx** on an **Ubuntu 16+** server:

### Installing Nginx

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

5. Check *Nginx* status.
      ```diff
      $ sudo systemctl status nginx
      ```

6. Start *Nginx*.
      ```diff
      $ sudo systemctl start nginx
      ```

7. Enable *Nginx* to automatically run on startup.
      ```diff
      $ sudo systemctl enable nginx
      ```

### Basic Configurations

8. Remove and add *default* file to *sites-available*.
      ```diff
      $ sudo rm /etc/nginx/sites-available/default && sudo vi /etc/nginx/sites-available/default
      ```

9. Generate DH parameters with OpenSSL (this will take a long while to finish).
	```diff
      $ cd /etc/ssl/certs; sudo openssl dhparam -out dhparam.pem 4096
      ``` 

11. Press <kbd>i</kbd> to enter *edit* mode.

12. Paste contents of [default.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/default.conf) (substitute appropriate values for domain names).

13. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

14. Create `snippets` folder.
      ```diff
      $ sudo mkdir /etc/nginx/sites-available/snippets
      ```

### Mime-Type Definitions

13. Create a *mime.types* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/mime.types
      ```

14. Press <kbd>i</kbd> to enter *edit* mode.

15. Paste contents of [mime.types](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/mime.types).

16. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### Proxy Configurations

17. Create a *proxy.conf* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/proxy.conf
      ```

18. Press <kbd>i</kbd> to enter *edit* mode.

19. Paste contents of [proxy.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/proxy.conf).

20. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### SSL Configurations

21. Create an *ssl-config.conf* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/ssl-config.conf
      ```

22. Press <kbd>i</kbd> to enter *edit* mode.

23. Paste contents of [ssl-config.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/ssl-config.conf).

24. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### Static Header Configurations

25. Create a *static-config.conf* config snippet.
      ```diff
      $ sudo vi /etc/nginx/sites-available/snippets/static-config.conf
      ```

26. Press <kbd>i</kbd> to enter *edit* mode.

27. Paste contents of [static-config.conf](https://github.com/amitschandillia/proost/raw/master/.documentation/configs/static-config.conf).

28. Press <kbd>Esc</kbd> and <kbd>:</kbd><kbd>w</kbd><kbd>q</kbd> to *save* and *quit*.

### Gzip Configurations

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
   
32. Uncomment all `gzip` directives and add a couple so the final snippet looks like this:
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
   
34. Reload *Nginx*.
      ```diff
      $ sudo /etc/init.d/nginx reload
      ```

35. Test gzip compression with `curl`.
      ```diff
      $ curl -H "Accept-Encoding: gzip" -I http://localhost/test.css
      ```
      If the output features `Content-Encoding: gzip`, the resource is being compressed.
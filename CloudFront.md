
## Table of Contents
 1. [Install and Test Basic Nginx](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#install-and-test-basic-nginx)
 2. [Set up Let's Encrypt](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#set-up-lets-encrypt)
 3. [Set up Nginx with Additional Configs](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let's-Encrypt#set-up-nginx-with-additional-configs)
	1. [Generate dhparam File](https://github.com/amitschandillia/proost/wiki/Setting-up-Nginx-and-Let%27s-Encrypt#generate-dhparam-file)
***
## Set up a New Distribution

Make sure you login as a **root user** (i.e., using the credentials used to originally sign up with AWS) and not any other user created through the IAM console. The SSL selection feature won't work for a non-root user.

### Create the New Distribution

 1. Visit AWS CloudFront homepage at [https://console.aws.amazon.com/cloudfront/home](https://console.aws.amazon.com/cloudfront/home) and login as root user (DO NOT login as any other user).

2. Click the **Create Distribution** button.

3. On the **Select a delivery method for your content** screen, click the **Get Started** button under **Web** to open the **Create Distribution** screen.

4. Click inside the **Origin Domain Name** textbox under **Origin Settings** and select the S3 bucket created earlier.

5. Scroll down to the **Origin Settings** section.

6. Select the **Redirect HTTP to HTTPS** option against **Viewer Protocol Policy**.

7. Select the **GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE** option against **Allowed HTTP Methods**.

8. Scroll down to the **Distribution Settings** section.

9. Enter the newly certified (sub-)domain(s) against **Alternate Domain Names (CNAMEs)** (e.g., *i.schandillia.com*). 
  
10. Select the **Custom SSL Certificate (example.com)** option against **SSL Certificate** and select the associated certificate from the dropdown below.

11. Scroll to the bottom and click the **Create Distribution** button to go back to the **CloudFront Distributions** screen.

12. The newly-created distribution would show **In Progress** in the **Status** column. Wait for it to change to **Deployed** (may take up to an hour at times).

13. Click the hyperlinked ID of the newly-created distribution under the **ID** column.

14. Find and copy the value for the **Domain Name** key in the expanded view; it looks something like *hq5qd66aoy9xw8.cloudfront.net*.

### Update DNS Records

15. Make a new entry in the domain's DNS records with the following values:

| |Name|Type|TTL|Data|
|---|---|---|---|---|
|**Description**|subdomain|CNAME|1h|CloudFront domain|
|**Example**|*i*|*CNAME*|*1h*|*hq5qd66aoy9xw8.cloudfront.net*|

16. Wait for the new DNS entry to propagate (may take from a few minutes to 72 hours) and test by visiting the new URL in a browser.
 
 2. Follow online instructions. You'll need an email address never used with AWS before.

17. Enter a valid phone number when asked. An automated call will verify this number before account activation. This step may throw an error at times in which case, contact AWS support for manual verification as instructed.

## Delete an Existing Distribution

Make sure the distribution to be deleted is *deployed* and not *in progress*.

 1. Visit AWS CloudFront homepage at [https://console.aws.amazon.com/cloudfront/home](https://console.aws.amazon.com/cloudfront/home) and login as root user (DO NOT login as any other user).

2. Locate and select the distribution to be deleted.

3. Click the **Disable** button.

4. Wait for **Status** column to show **Deploy** against the selected distribution, in case it's **In Progress**.

5. Once deployed, click the **Delete** button while the distribution is still selected.

6. Click the **Close** button on the alert popup.
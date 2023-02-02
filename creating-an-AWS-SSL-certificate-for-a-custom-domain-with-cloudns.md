This allows the setup to be completely free. However, whilst you tend to have to learn more with the DIY approach, the path is usually not as easy! But that is why this wiki is here! :)


Validation:

AWS > 
copy the following information:
  CNAME name
  CNAME value

cloudns > select your custom domain > CNAME > Add new record > 
  Type: CNAME
  Host: .customdomainname.com
  Points to: 
    Hit Save!

**Value**: an alias that points to an AWS domain that ACM uses to automatically renew your certificate
**Name**: 


Whilst the ACM certificate says it will expire in 45 days, ACM automatically renews your certificate as long as the certificate is in use and your CNAME record remains in place. 

https://medium.com/hackernoon/getting-a-free-ssl-certificate-on-aws-a-how-to-guide-6ef29e576d22
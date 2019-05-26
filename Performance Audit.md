Diagnostics of “http://todolistme.net/” performance:
  

## Auditing Score: 48%  

![Testing](./images/performance-audit.png)

## Summary of Performance analysis

![Testing](./images/performance-performance.png)  
**Note**: **Idle** - This entails work that is done in the background, especially work that is not needed at load[[1](#1)].  
  
## Network use analysis

![Testing](./images/performance-network.png)

# Performance issues

-	The file “jquery-ui.js” is the top largest resource as shown by “network use analysis”; there are also other JavaScript files with large size.  
-	The 2nd file in the largest size resources is the image file “texture.png, shown by the “network use analysis”.  
-	Scripting is taking the most part of loading process.  
  
References:  
[<a name="1">1]:   https://www.afasterweb.com/2015/10/10/the-rail-performance-model/

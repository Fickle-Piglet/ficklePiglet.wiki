1. first update apt-get package lists

```sudo apt-get update```

2. apt-get install node.js dependencies

```sudo apt-get install -y build-essential openssl libssl-dev pkg-config```

3. Download and Install Node

-go to the home directory

```cd ~```



4.find nodejs source code from node.js download page (copy link address from the source code button) and download it onto your instance

```wget http://nodejs.org/dist/v0.12.0/node-v0.12.0.tar.gz```

5.extract the tar



```tar xvf node-v* (asterix denotes version) ```



6. cd into hte new directory



```cd node-v (replace  with the version number here)```



7.configure



```./configure```



8. then make (Grab a cup of coffee, and then drink it… this may take a while)


```make```


7.now that you have made the install actually install it!



```sudo make install```

8. delete source code


```cd ~```


```rm -rf node-v*```


9. make the /var/www directory



```sudo mkdir /var/www```



10.go to that dir



```cd /var/www```


11.clone your file here from your github repository


12.install express



```sudo npm install express```



13.Install pm2 globally so that we can run node processes and do other stuff at the same time


```sudo npm install pm2 -g```



14.Go to your server.js and use pm2 to start the server



```pm2 start server.js```



**other stuff to remember (pm2 stop , pm2 restart , pm2 list, pm2 monit, pm2 info ___)**



15. install nginx via apt-get


```sudo apt-get install nginx```



16. navigate to sites-available


```cd /etc/nginx/sites-available```



17.create a new file

sudo touch your-app-name.com <- name it your site name and put this into it



```javascript 
server {

   listen 80;



   server_name example.com; <- your site name



   location / {

       proxy_pass http://YOUR-PRIVATE-IP:8000; <-private ip and port number

       proxy_http_version 1.1;

       proxy_set_header Upgrade $http_upgrade;

       proxy_set_header Connection 'upgrade';

       proxy_set_header Host $host;

       proxy_cache_bypass $http_upgrade;

   }

}
```


18.create a symlink between the file and one in sites-enabled



```sudo ln -s /etc/nginx/sites-available/your-app-name.com /etc/nginx/sites-enabled/your-app-name.com```



```cd /etc/nginx/sites-available```



```sudo rm -r default```



19.start nginx

```sudo service nginx start```



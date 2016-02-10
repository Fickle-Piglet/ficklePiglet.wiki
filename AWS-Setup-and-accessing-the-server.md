# Create Amazon AWS Instance
1. Create a new amazon aws ec2 instance (Ubuntu)
2. Configure security group to allow ssh and http
3. Generate a new pem key **IMPORTANT: download to a safe place. You need this to access your server**

# Accessing AWS Instance

1. Open the terminal to where your pem key lives
2. ssh into your server
```ssh -i YOUR_KEY.pem ubuntu@YOUR_DNS_ADDRESS```

# Setting up Server environment
first update apt-get package lists

```sudo apt-get update```

apt-get install node.js dependencies

```sudo apt-get install -y build-essential openssl libssl-dev pkg-config```

Go to the home directory

```cd ~```


Find nodejs source code from node.js download page (copy link address from the source code button) and download it onto your instance

```wget http://nodejs.org/dist/v0.12.0/node-v0.12.0.tar.gz```

Extract the tar

``` tar xvf node-v* (asterix denotes version) ```

Cd into the new directory

```cd node-v (replace  with the version number here)```

Configure

``` ./configure ```


Then make (Grab a cup of coffee, and then drink it… this may take a while)


``` make ```


Now that you have made the install actually install it!


``` sudo make install ```

Delete source code


```cd ~```


```rm -rf node-v*```


Make the /var/www directory



```sudo mkdir /var/www```



Go to that dir


```cd /var/www```


Clone your file here from your github repository


Install express

```sudo npm install express```

Install pm2 globally so that we can run node processes and do other stuff at the same time


```sudo npm install pm2 -g```



Go to your server.js and use pm2 to start the server

```pm2 start server.js```

**other stuff to remember (pm2 stop , pm2 restart , pm2 list, pm2 monit, pm2 info ___)**



Install nginx via apt-get


```sudo apt-get install nginx```



Navigate to sites-available


```cd /etc/nginx/sites-available```



Create a new file

sudo touch your-app-name.com <- name it your site name and put this into it



```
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


Create a symlink between the file and one in sites-enabled



```sudo ln -s /etc/nginx/sites-available/your-app-name.com /etc/nginx/sites-enabled/your-app-name.com```



```cd /etc/nginx/sites-available```



```sudo rm -r default```



Start nginx

```sudo service nginx start```

Your Server should now live at the public ip address amazon provides you



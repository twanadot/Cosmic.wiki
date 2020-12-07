<a id="user-content-introduction" class="anchor" href="#introduction" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Introduction</h3>
<p>The LEMP software stack is a group of software that can be used to serve dynamic web pages and web applications. The name “LEMP” is an acronym that describes a Linux operating system, with an (E)Nginx web server. The backend data is stored in a MariaDB database and the dynamic processing is handled by PHP.</p>
<p>In this guide, you’ll install a LEMP stack on a Debian 10 server using MariaDB with <code>Arcturus Morningstar/Catalogue &amp; Cosmic</code></p>
<h3>
<a id="user-content-step-1--installing-the-nginx-web-server" class="anchor" href="#step-1--installing-the-nginx-web-server" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step 1 — Installing the Nginx Web Server</h3>
<p>In order to serve web pages to your site visitors, we are going to employ Nginx, a popular web server which is well known for its overall performance and stability.</p>
<p>All of the software you will be using for this procedure will come directly from Debian’s default package repositories. This means you can use the apt package management suite to complete the installation.</p>
<pre><code>$ sudo apt update
</code></pre>
<h3>
<a id="user-content-step-2--installing-mariadb" class="anchor" href="#step-2--installing-mariadb" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step 2 — Installing MariaDB</h3>
<p>Now that you have a web server up and running, you need to install the database system to be able to store and manage data for your site.</p>
<pre><code>$ sudo apt install mariadb-server
$ sudo mysql_secure_installation

$ sudo mariadb
</code></pre>
<p>For increased security, it’s best to have dedicated user accounts with less expansive privileges set up for every database, especially if you plan on having multiple databases hosted on your server. To demonstrate such a setup, we’ll create a database named example_database and a user named example_user, but you can replace these names with different values.
To create a new database, run the following command from your MariaDB console:</p>
<p><code>MariaDB [(none)] =&gt;</code></p>
<ol>
<li><code>CREATE DATABASE example_database;</code></li>
<li><code>GRANT ALL ON example_database.* TO 'example_user'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;</code></li>
<li><code>  FLUSH PRIVILEGES;</code></li>
<li><code> exit;</code></li>
</ol>
<h3>
<a id="user-content-step-3--installing-php" class="anchor" href="#step-3--installing-php" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step 3 — Installing PHP</h3>
<p>You have Nginx installed to serve your content and MySQL installed to store and manage your data. Now you can install PHP to process code and generate dynamic content for the web server.</p>
<pre><code>$ sudo apt update
$ sudo sudo apt upgrade -y &amp;&amp; sudo reboot

$ sudo apt -y install lsb-release apt-transport-https ca-certificates 
$ sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
$ echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
$ sudo apt upgrade
</code></pre>
<p>To install the php-fpm and php-mysql packages, run:</p>
<pre><code>$ sudo apt-get install nginx php7.4-fpm
$ sudo apt install php7.4-common php7.4-mysql php7.4-xml php7.4-xmlrpc php7.4-curl php7.4-gd php7.4-imagick php7.4-cli php7.4-dev php7.4-imap php7.4-mbstring php7.4-opcache php7.4-soap php7.4-zip php7.4-intl -y
</code></pre>
<p>Check if PHP7.4 is succesfully installed</p>
<pre><code>$ php-fpm7.4 -v
</code></pre>
<h3>
<a id="user-content-step-4--configuring-nginx-to-use-the-php-processor" class="anchor" href="#step-4--configuring-nginx-to-use-the-php-processor" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step 4 — Configuring Nginx to Use the PHP Processor</h3>
<p>Create Server Block Files for Each Domain, your root domain and images where the SWF is located.
Change example.com for your domain where Cosmic running.</p>
<pre><code>$ sudo nano /etc/nginx/sites-available/example.com
</code></pre>
<p>Open the new file you created in your text editor with sudo privileges and paste the code below.</p>
<pre><code>server {
	listen 80;
	listen [::]:80;

	root /var/www/example.com/Cosmic/public;
	index index.php index.html index.htm;

	server_name example.com www.example.com;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}

	location ~ \.php$ {
		include snippets/fastcgi-php.conf;
		fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
	}
} 
</code></pre>
<p>Next, we need to modify the server_name to match requests for our first domain. We can additionally add any aliases that we want to match. We will add a <a href="http://www.example.com" rel="nofollow">www.example.com</a> alias to demonstrate.</p>
<p><strong>Create the Second Server Block File</strong></p>
<pre><code>$ sudo nano /etc/nginx/sites-available/images.example.com
</code></pre>
<p>Open the new file you created in your text editor with sudo privileges and paste the code below.</p>
<pre><code>server {
	listen 80;
	listen [::]:80;

	root /var/www/images.example.com;
	index index.html index.htm;

	server_name images.example.com www.images.example.com;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}
}
</code></pre>
<p><strong>Step Four: Enable your Server Blocks and Restart Nginx</strong></p>
<p>Now that we have our server block files, we need to enable them. We can do this by creating symbolic links from these files to the sites-enabled directory, which Nginx reads from during startup.</p>
<p>We can create these links by typing:</p>
<pre><code>$ sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
$ sudo ln -s /etc/nginx/sites-available/images.example.com /etc/nginx/sites-enabled/
</code></pre>
<p>restart Nginx to enable your changes:</p>
<pre><code>$ sudo systemctl reload nginx
</code></pre>
<h3>
<a id="user-content-step-5--install-cosmic" class="anchor" href="#step-5--install-cosmic" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step 5 — Install Cosmic</h3>
<pre><code>$ sudo mkdir /var/www/example.com
$ cd /var/www/example.com

$ sudo apt install git
$ sudo git clone https://github.com/devraizer/Cosmic.git ./

$ cd /var/www/example.com/Cosmic
    $ sudo apt install curl
$ curl -s https://getcomposer.org/installer | php

$ php composer.phar update

$ sudo chmod 777 App
$ sudo chmod 777 public
</code></pre>
<h3>
<a id="user-content-step-6--configure-arcturus-morningstar" class="anchor" href="#step-6--configure-arcturus-morningstar" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step 6 — Configure Arcturus Morningstar</h3>
<pre><code>$ mkdir /home/Arcturus
$ cd /home/Arcturus
$ wget https://git.krews.org/morningstar/Arcturus-Community/uploads/79714cdd8e8a45d3d8eab3d79608d8bf/2-3-0.zip

$ sudo apt-get install unzip
$ unzip 2-3-0.zip
</code></pre>
<p>Import Morningstar database to mariadb-mysql
Fill in your username and password you already setup in Step 2 — Installing MariaDB.</p>
<pre><code>$ mysql -u username -p database &lt; /home/Arcturus/morningstar-base-2-3.0.sql
	&gt; enter password
</code></pre>
<p><strong>Wait untill its done...</strong></p>
<p>Edit config.ini and change default database settings to your database settings.</p>
<pre><code>$ sudo nano config.ini
</code></pre>
<p>Linux is built that when you close your SSH your session will be lost and everything will close
That means that if your emulator is running it will be closed when you close your session.
For that we have a program called screen that everything runs in the background.</p>
<pre><code>$ sudo apt install screen
$ sudo apt install default-jre

$ sudo screen
</code></pre>
<p><strong>Press space 2 times.</strong></p>
<pre><code>$ java -jar Habbo-2.2.2-jar-with-dependencies.jar
</code></pre>
<p>Emulator is now running, to run it in the background <code>press ctrl - a + b</code>.</p>
<h3>
<a id="user-content-step-7--install-morningstar-catalogue" class="anchor" href="#step-7--install-morningstar-catalogue" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Step 7 — Install Morningstar Catalogue</h3>
<pre><code>$ sudo mkdir /var/www/images.example.com
$ sudo cd /var/www/images.example.com
$ sudo wget https://git.krews.org/morningstar/morningstar-catalogue/-/archive/master/morningstar-catalogue-master.zip

$ unzip morningstar-catalogue-master.zip

$ mysql -u username -p database &lt; /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_clothing.sql
	&gt; enter password
$ mysql -u username -p database &lt; /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_club_offers.sql
	&gt; enter password
$ mysql -u username -p database &lt; /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_featured_pages.sql
	&gt; enter password
$ mysql -u username -p database &lt; /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_items.sql
	&gt; enter password	
$ mysql -u username -p database &lt; /var/www/images.example.com/morningstar-catalogue-master/SQL/catalog_pages.sql
	&gt; enter password
$ mysql -u username -p database &lt; /var/www/images.example.com/morningstar-catalogue-master/SQL/gift_wrappers.sql
	&gt; enter password
$ mysql -u username -p database &lt; /var/www/images.example.com/morningstar-catalogue-master/SQL/items_base.sql
	&gt; enter password

$ mv /var/www/images.example.com/morningstar-catalogue-master/SWF/ms-swf /var/www/images.example.com/library

$ cd /var/www/images.example.com/library/gamedata

$ sed -i -- 's/localhost/images.example.com/g' external_variables.txt
$ sed -i -- 's/ms-swf/library/g' external_variables.txt

$ cd override
	
$ sed -i -- 's/localhost/images.example.com/g' external_override_variables.txt
$ sed -i -- 's/ms-swf/library/g' external_override_variables.txt
</code></pre>
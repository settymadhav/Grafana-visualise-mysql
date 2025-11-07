
# Project Title
1. ⚙️ Step 1: Install and Secure MySQL on Ubuntu
First, you need to get the MySQL server running on your Ubuntu machine.
1.	Update Package Lists: Open your terminal and refresh your package manager's lists.
sudo apt update


## Screenshots1

![App Screenshot](https://i.postimg.cc/QNyhWy5j/Screenshot-2025-11-07-103243.png)
## Step 2
2.	Install MySQL Server: This command installs the server software.
sudo apt install mysql-server -y

## Screenshots2
![App Screenshot](https://i.postimg.cc/PrHsZnx9/Screenshot-2025-11-07-103404.png)
## Step3
3.	Run the Secure Installation Script: This is a critical step. The script will guide you through setting a root password, removing anonymous users, and securing your server.
sudo mysql_secure_installation
  
Note: For the "Validate Password Component," it's safe to say 'no' (n) if you want to use a simple password for this test. For a production server, you would want this enabled.

## Screenshots3
![App Screenshot](https://i.postimg.cc/0jDnNWFL/Screenshot-2025-11-07-103551.png)

![App Screenshot](https://i.postimg.cc/PrHsZnx9/Screenshot-2025-11-07-103404.png)
## Step4
4.	Check Service Status: Verify that the MySQL server is active and running.
sudo systemctl status mysql

## Screenshots4
![App Screenshot](https://i.postimg.cc/3whTrVqG/Screenshot-2025-11-07-103728.png)

## Step5
2. 🗃️ Step 2: Create Dummy Database, User, and Data
Now, let's log in to MySQL and create the database Grafana will connect to.
1.	Log in to MySQL as Root:
sudo mysql

## Screenshots 5
![App Screenshot](https://i.postimg.cc/HxVHF5KN/Screenshot-2025-11-07-103816.png)
## Step6
2.	Create a New Database: Let's call it grafana_dummy_db.
CREATE DATABASE grafana_dummy_db;

## Screenshots 6
![App Screenshot](https://i.postimg.cc/TYcSq1NZ/Screenshot-2025-11-07-103901.png)
## Step 7
3.	Create a New User for Grafana: It's bad practice to use the root user. Let's create a dedicated, read-only user for Grafana.
        
        Replace YourStrongPassword with a password of your choice.

        '%' allows the user to connect from any IP address (which is useful if Grafana is on another server or in a Docker container). If Grafana is on the same machine, you can use 'localhost'.
        
CREATE USER 'grafana_user'@'%' IDENTIFIED BY 'aDYPU@12345';

## Screenshots 7
![App Screenshot](https://i.postimg.cc/g2ZhbL9D/Screenshot-2025-11-07-104253.png)
## Step 8
Grant Privileges: Give your new user SELECT (read-only) permission on the new database.

GRANT SELECT ON grafana_dummy_db.* TO 'grafana_user'@'%';

## Screenshots 8
![App Screenshot](https://i.postimg.cc/SNT0bjLM/Screenshot-2025-11-07-104353.png)
## Step 9
Apply Changes:

FLUSH PRIVILEGES;

## Screenshots 9
![App Screenshot](https://i.postimg.cc/vTTzr81w/Screenshot-2025-11-07-104447.png)
## Step 10
6.	Create a Table and Add Data: Now, let's create a sample table. Time-series data is best for Grafana.

-- Switch to your new database

USE grafana_dummy_db;
 

-- Create a table to store dummy server metrics

CREATE TABLE server_metrics (

    time_stamp DATETIME NOT NULL,

    server_name VARCHAR(50) NOT NULL,

    cpu_usage DECIMAL(5, 2),

    memory_usage_mb INT

);

-- Insert some sample data

INSERT INTO server_metrics (time_stamp, server_name, cpu_usage, memory_usage_mb) VALUES

(NOW() - INTERVAL 4 HOUR, 'web-server-01', 15.5, 1024),

(NOW() - INTERVAL 4 HOUR, 'db-server-01', 25.2, 4096),

(NOW() - INTERVAL 3 HOUR, 'web-server-01', 18.1, 1150),

(NOW() - INTERVAL 3 HOUR, 'db-server-01', 30.0, 4120),

(NOW() - INTERVAL 2 HOUR, 'web-server-01', 12.0, 1000),

(NOW() - INTERVAL 2 HOUR, 'db-server-01', 22.7, 4100),

(NOW() - INTERVAL 1 HOUR, 'web-server-01', 14.2, 1080),

(NOW() - INTERVAL 1 HOUR, 'db-server-01', 28.5, 4150),

(NOW(), 'web-server-01', 20.0, 1200),

(NOW(), 'db-server-01', 35.1, 4200);




## Screenshots 10
![App Screenshot](https://i.postimg.cc/jqnvS2rY/Screenshot-2025-11-07-104604.png)

![App Screenshot](https://i.postimg.cc/QtmDBm7B/Screenshot-2025-11-07-104639.png)

![App Screenshot](https://i.postimg.cc/tJr9ckCC/Screenshot-2025-11-07-104711.png)
## Step 11
7.	Exit MySQL:
SQL
EXIT;

## Screenshots 11
![App Screenshot](https://i.postimg.cc/bN25WLvW/Screenshot-2025-11-07-104744.png)
## Step 12
3. 🌐 Step 3: Configure MySQL and Grafana Connection

By default, MySQL only listens for connections from localhost. If your Grafana is on a different machine, you must allow remote connections.

1.	Edit MySQL Config File:

sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf



## Screenshots 12
![App Screenshot](https://i.postimg.cc/7Pczbnnd/Screenshot-2025-11-07-104858.png)
## Step 13
2.	Change Bind Address: Find the line that says bind-address = 127.0.0.1. Change it to allow all IPs:

Ini, TOML

bind-address = 0.0.0.0

Press Ctrl+O to save and Ctrl+X to exit.

3.	Restart MySQL:

sudo systemctl restart mysql

4.	(If using a firewall) Allow Port 3306: If you have ufw (Uncomplicated Firewall) enabled:

sudo ufw allow 3306/tcp


## Screenshots 13
![App Screenshot](https://i.postimg.cc/xCBKrvsZ/Screenshot-2025-11-07-105433.png)
## Step 14
Add Data Source in Grafana:


Log in to your Grafana web interface.


On the left menu, go to Connections (plug icon) -> Data sources.


Click Add data source.


Search for and select MySQL.


Fill in the connection details:


Host: Your-Ubuntu-Server-IP:3306


Database: grafana_dummy_db


User: grafana_user


Password: YourStrongPassword


TLS/SSL Mode: disable (for this test)


Click Save & test. You should see a green "Database connection OK" message.

## Screenshots 14
![App Screenshot](https://i.postimg.cc/Znn4NQ6C/Screenshot-2025-11-07-105622.png)

![App Screenshot](https://i.postimg.cc/K8DGdtcc/Screenshot-2025-11-07-105824.png)

![App Screenshot](https://i.postimg.cc/sfGV3kfb/Screenshot-2025-11-07-110815.png)

![App Screenshot](https://i.postimg.cc/PxgnLqrd/Screenshot-2025-11-07-110845.png)
## Step 15
4. 📊 Step 4: Create a Grafana Dashboard
Let's use the dummy data to build a graph.


Create a New Dashboard:


On the left menu, click the Dashboards (four squares) icon.


Click New -> New Dashboard.


Click Add visualization.


Select Data Source: At the top, select your MySQL data source.


Enter the Query:


At the bottom, click the </> Code button to open the query editor.


Delete any placeholder text and paste in the following SQL query:

## Screenshots 15
![App Screenshot](https://i.postimg.cc/XYJ1bb4d/Screenshot-2025-11-07-111253.png)

![App Screenshot](https://i.postimg.cc/CLdbMLB3/Screenshot-2025-11-07-111606.png)

## Step 16
3.	Enter the Query:

o	At the bottom, click the </> Code button to open the query editor.
o	Delete any placeholder text and paste in the following SQL query:
SQL


SELECT

  time_stamp AS "time",  -- Grafana needs a column named 'time'

  server_name AS "metric", -- This will name the lines (e.g., 'web-server-01')
  cpu_usage               -- This is the value to plot

FROM
  server_metrics

WHERE
  $__timeFilter(time_stamp) -- 
  This macro lets Grafana's time picker control the query
ORDER BY
  time_stamp ASC;

4.	Visualize!

o	If you see "No data," change the time range at the top right of the dashboard from "Last 6 hours" to "Last 6 hours" or "Last 2 days". This will ensure your sample data is visible.

o	On the right-hand panel, you can change the visualization type. It should default to Time series, which is perfect.

o	You should now see two lines on your graph: one for web-server-01 and one for db-server-01, plotting their CPU usage over time.

 
5.	Save Your Dashboard:

o	Click Apply in the top right of the panel.

o	Click the Save (disk) icon at the top of the dashboard.

o	Give your dashboard a name (e.g., "MySQL Server Metrics") and click Save.
You now have a complete, working Grafana dashboard visualizing data from your MySQL server!



## Screenshots 16

![App Screenshot](https://i.postimg.cc/kGRMZZDn/Screenshot-2025-11-07-113154.png)
![App Screenshot](https://i.postimg.cc/ZqfdzGYB/Screenshot-2025-11-07-120721.png)
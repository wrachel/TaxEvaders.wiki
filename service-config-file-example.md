 [Unit]
 Description=Java
 After=network.target

 [Service]
 User=ubuntu
 Restart=always
 ExecStart=java -jar /home/ubuntu/TaxEvaders/target/serving-web-content-0.0.1-SNAPSHOT.jar

 [Install]
 WantedBy=multi-user.target
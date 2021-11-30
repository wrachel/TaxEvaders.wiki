Model: Raspberry Pi 4

      -model will be accessed by remote desktop(VNC viewer)

Following commands should be done in order

Setup commands

     install packages:

     sudo apt update & sudo apt upgrade        

     sudo apt install default-jre default-jdk maven  

     clone repository: 

     cd 
 
     cd ~
 
    navigate to home directory

     git clone https://github.com/wrachel/TaxEvaders.git

    cd TaxEvaders

    sudo mvn spring-boot:run

Creating a service

    cd /etc/systemd/system/


    directory with symlinks (shortcuts to other files)
 
    sudo touch TaxEvaders.service
 
    sudo systemctl start TaxEvaders
 
    sudo systemctl status TaxEvaders
 
     cd /etc/nginx/sites-available
 
    sudo touch TaxEvaders
 
    sudo ln -s /etc/nginx/sites-available/TaxEvaders /etc/nginx/sites-enabled
 
    sudo nginx -t
 
    sudo systemctl restart nginx


  
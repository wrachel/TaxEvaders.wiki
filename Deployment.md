Model: Raspberry Pi 4

      -model will be accessed by remote desktop(VNC viewer)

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
 
  sudo touch AllHailTheHolyScrumMaster.service
 
  sudo systemctl start AllHailTheHolyScrumMaster
 
  sudo systemctl status AllHailTheHolyScrumMaster
 
  cd /etc/nginx/sites-available
 
  sudo touch AllHailTheHolyScrumMaster
 
  sudo ln -s /etc/nginx/sites-available/AllHailTheHolyScrumMaster /etc/nginx/sites-enabled
 
  sudo nginx -t
 
  sudo systemctl restart nginx


  
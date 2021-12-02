Specs:

       AWS ubuntu 20 EC2 instance 

              -used to host and deploy website 

Plans:

    -Deploy website through the EC2 instance and update it at least once a week

Setup instance:

   1. Choose ubuntu 20

   2. on choose instance type, choose t2.micro to be free tier eligible

   3. use default settings on steps 3-5

   4. On configure security group step, add rules for http and https, change ssh "source" to "my ip"

   5. hit review and launch, create a new ssh key and download the ssh key

SSH command to access instance:
    
     -open up cmd

     -type: ssh -i sshkeypathfile ubuntu@publicipv4dnsofinstance

After successful SSH login:

1. update instance:
     
        -sudo apt update

        -sudo apt upgrade

2.downloading java and maven:

        -sudo apt install default-jre

        -sudo apt install default-jdk

        -sudo apt install maven
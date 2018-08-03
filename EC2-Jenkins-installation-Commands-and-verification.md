Install Jenkins
1. wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add - 
2. echo deb https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list
3. sudo apt-get update 
4. sudo apt-get install jenkins 
5. sudo systemctl start jenkins 
6. sudo systemctl status jenkins 

For EC2 instance
open port 8080



uninstall Jenkins
sudo apt-get remove jenkins



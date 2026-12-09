## How to build and run the Docker container.

### build
docker build -t url-shortener .    

### run
docker run -d --name url-shortener -p 3000:3000 url-shortener

## How to configure the Ansible inventory and any required collections.
im gonna be honest I'm not completely sure but you need to install geerlingguy.docker

ansible-galaxy role install geerlingguy.docker

## How to execute the Ansible playbook.
ansible-playbook --private-key PATH/TO/KEY -i inventory.ini deploy.yml

## How to verify the deployed application using `curl`.

use curl within the VM that the app was deployed to and run the following:

curl -i http://localhost:3000/

this will check whether or not the application is running

you can also access the app on another machine connected to the same network using the VM's external ip instead of localhost

curl -i http://YOUR-VMS-EXTERNAL-IP:3000/

## Use of Large Language Models

During this project, I used the LLM ChatGPT to give me pointers as to what parts of my ansible playbook needed changing, without outright telling me how to do it. I would provide what I had up to that point and it would give responses that pointed out a part of the playbook that needed changing, along with links to ansible community documentation so I could tinker around on my own without getting spoonfed the right answer. I also used it to troubleshoot errors during playbook runtime and actual network testing


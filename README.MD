# Ansible 

## Setup
1. Create 3 EC2 Instance of Amazon Linux connect it.
2. First instance go to .ssh folder create key-pair like 
```
ssh-keygen
``` 
3. To check keys 
```
ll
```
4. Copy public_ip of generated key and paste in 2nd and 3rd EC2 insance,paste at "authorized_key" folder.
5.  To check it is connected
```
ssh -i id_rsa ec2_user@<public_ip>
```
6. Type YES , then it will connect
---

## Ansible Installation
```
sudo yum install ansible -y
ansible --version
```

1. Create a file in cd /opt/
```
sudo nano inventory
```
2. In this paste 2nd and 3rd instance public_ip and save it
3. Check its connection
```
ansible -m ping all -i /opt/inventory
```
4. write yes it will connect.


---

### Examples

1. Creating a file on nodes
```
ansible -i /opt/inventory all -b -a "touch /opt/xyz"
```

## To Create group of servers like [servers]
2. creating a group of servers to create folder

```
[servers]
public_ip
```
```
ansible -i /opt/inventory servers -a -b "mkdir /opt/pqr"
```

- To check nodes files from master node
```
ansible -i /opt/inventory all -a -b "ls -lrth/opt"
```

## Modules

1. create a file using module
```
ansible -i /opt/inventory all -b -m file -a "name= /opt/jenkinsfile state=file"
```
2. Installing git on nodes
```
ansible -i /opt/inventory all -b -m yum -a "name=git  state=present"
```
---
## Ex - Installing Apache on nodes with index.html file

1. yum install httpd -y
```
ansible -i /opt/inventory all -b -m yum -a "name=httpd  state=present"
```
2. systemctl start httpd/service httpd start
```
ansible -i /opt/inventory all -b -m service -a "name=httpd  state=started"
```
3. /var/www/html -> index.html
```
ansible -i /opt/inventory all -b -m copy -a "src=/opt/index.html  dest=/var/www/html/index.html"
```


## Ansible-Playbook
- Installing git on nodes using this 
```
ansible -i /opt/inventory all -b -m yum -a "name=git  state=present"
```
- creating playbook of above example
```
nano playbook1.yaml
```
```
---
- name: Install git on node
  hosts: all
  become: yes
  tasks:
    - name: Installing Git
      yum: 
        name: git
        state: present   
```
- To run this playbook
```
ansible-playbook -i /opt/inventory playbook1.yaml
```


### Ex - Deploying simple index.html on node
- creating playbook
```
nano dep-book.yaml
```
```
- name: Install git , httpd,start service deploy
  hosts: all
  become: yes
  tasks:
    - name: Installing Git
      yum: 
        name: git
        state: present  
    - name: Installing httpd
      yum: 
        name: httpd
        state: present  
    - name: httpd service start
      service: 
        name: httpd
        state: started
    - name: Deploying index.html
      copy: 
        src: /opt/index.html
        dest: /var/www/html/index.html    
```
- To run this playbook
```
ansible-playbook -i /opt/inventory dep-book.yaml
```

- To run on perticular server without changing playbook , use limit

```
ansible-playbook -i /opt/inventory --limit servers dep-book.yaml
```
- To run perticular task in playbook use tag

give a tag
```
  - name: Deploying index.html
      copy: 
        src: /opt/index.html
        dest: /var/www/html/index.html
        tags:copy_code
```
run playbook using tag
```
ansible-playbook -i /opt/inventory dep-book.yaml --tags=copy_code
```


- To run shell command in playbook for display httpd status using register and debug
```
- name: httpd status
  shell:systemcl status httpd
  register:output_status
  tags:service_httpd

- name:Display httpd status
  debug:
     var:output_status
  tags:service_httpd
```
# AutoDeploy Python Application with Jenkins (freestyle)
---
**This project demonstrates automatic deployment of a Python application using Jenkins Freestyle Jobs.**

## Technologies Used

- Jenkins (Freestyle Jobs)

- Python 3

- Linux (Ubuntu )

- Git & GitHub

- Virtual Environment (venv)
---

## Architecture

![](./IMG/node-deploy.drawio.png)

---

## Jenkins Freestyle Job Setup

### Step 1: Run jekins Ec2 server 
- Add 5000 port number to security group for python

![](./IMG/ec2.png)
![](./IMG/SG.png)

### Step 2:  Create New Job

1. Open Jenkins Dashboard
2. Click New Item

3. Enter job name

4. Select Freestyle Project

5. Click OK

![](/IMG/python-install.png)

### Step 3: Build Steps 

01-python-install-job
- Click on build step
- select excute shell 
- command
```
sudo apt install python3 
sudo apt install python3-pip 
sudo apt install python3-venv -y
```
![](./IMG/job-1.png)

### Step 4: Post build Action 
 
- click on post build action 
- Build other project 
- Give exact name as other job name 
- select Trigger only if build is stable 
- click save

### Step 5 : Install Git pulgin
- Go to jenkins setting 
- select pulgin 
- search git 
- install it 
- trick restart jekins 

![](./IMG/install%20git-%20pulgin.png)


### Step 6 : Copy the url of repo from Github

- Go to github 
- copy the repo url of project

![](./IMG/git-url.png)

Create 2nd Job name - python-build
- select git 
- paste the repository URL here 
- click save

    ![](./IMG/git-clone.png)

- Click on build step
- select excute shell 
 
- command
```
python3 -m venv myenv
. myenv/bin/activate
pip install -r requirements.txt
```

click on post build action 
- Build other project 
- Give exact name as other job name 
- select Trigger only if build is stable 
- click save

![](./IMG/job2.png)


Create 3rd Python-deploy
 - Click on build step
- select excute shell 
- command 
```
cd /var/lib/jenkins/workspace/python-build
. myenv/bin/activate
which python
python --version
python app.py
```
- click on SAVE
![](./IMG/python-deploy.png)
![](./IMG/job3.png)

### Step 7 : Output 
- Copy the public ip of ec2 instance
- paste on browser 
- add 3000 port after public ip 
- example- 
    31.213.2.0:5000
    
    ![](./IMG/output.png)
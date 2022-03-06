Once the application is developed, python needs python interpreter to run the application on any system.

python2 - 2000 to 2010
python3- 2008 till present

yum install python2
yum install python36

python2 -V -- use -V option to know exact version

Python code uses .py extension. Run the application using python2 app.py

Package Management in Python - pip

pip2 -V -- for python2
pip3 -V -- for python3

pip install packagename
pip install flask

![image](https://user-images.githubusercontent.com/51059319/156875853-33a99198-d5af-42bf-9354-b2230bb1a72b.png)

Identify path that pip looks for packages:
sys.path

![image](https://user-images.githubusercontent.com/51059319/156875920-9953329c-e235-45a2-9e79-9c9ae070bd29.png)

![image](https://user-images.githubusercontent.com/51059319/156876025-e126af56-8b6f-4333-a216-22b380fb81c0.png)

pip install flask --upgrade
pip uninstall flask

![image](https://user-images.githubusercontent.com/51059319/156876122-bfa9153c-1386-42c5-bf9d-9ea0d72f0b2b.png)


egg files can be used directly without extracting it. Wheel files needs to be extracted before it can be used.

For production environments, flask should not be used. Use other web server such as Gunicorn. Other deployments for web servers can be done on uWSGI, Gevent or twisted web.

gunicorn main:app -w 2   # run main.py file and application named: app with 2 workers

Create a BusApp by using Django

1.system Architecture

output file


2.workflow



urls  ------  views  ------  UI



3.Tools and Framework




Sql,
python,
html,
css,
js,
django Framework




4.Installation



vs code


py -m venv 'name'
pip install django 
django-admin startproject 'project_name'
py manage.py startapp 'appname'
python manage.py runserver







You can reset the password with this command:


python manage.py shell


 
from django.contrib.auth.models import User
user = User.objects.get(username='your_admin_username')
user.set_password('newpassword')
user.save()
exit()





deploy the server

ngrok http 8000

Forwarding                    https://abcd1234.ngrok.io -> http://localhost:8000

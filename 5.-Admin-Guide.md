# Search Expiration Service

SWIRL can automatically expire Search and their associated (linked) Result objects, to ensure you don't end up storing everything anyone has ever searched for. (Unless you want to, of course.)

To learn more about this feature, refer to the [Using SWIRL - Search Expiration & Retention](#search-expiration)

To enable this feature you must start the [Celery Beats](INSTALLATION_GUIDE.md#7-start-celery-beats) service as described in the Installation Guide.

```
celery -A swirl_server beat -l INFO --scheduler django_celery_beat.schedulers:DatabaseScheduler
```

By default, the service runs every hour. You can change this in the [Django settings](../swirl_server/settings.py):

```
CELERY_BEAT_SCHEDULE = {
    # Executes every hour
    'expire': { 
         'task': 'expirer', 
         'schedule': crontab(minute=0,hour='*'),
        },          
}
```

You can also change it using the Django Console here: http://127.0.0.1:8000/admin/django_celery_beat/crontabschedule/ 

![Django console crontab page](./images/django_admin_console_crontab.png)

:warning: If you change the crontab entry in the database, and don't change the CELERY_BEAT_SCHEDULE as well, that schedule will be restored
if/when you restart SWIRL.

For more information on Celery consult [Configuring Celery, Beats and RabbitMQ](#configuring-celery-beats--rabbitmq)

# Service Startup & Daemonization

## Using swirl.py

For most normal operation, use swirl.py to start, stop or restart services. 
It is located in the swirl_server directory, along with manage.py.

* To start services:

```
python swirl.py start
```

One or more services may be specified, e.g.:

```
python swirl.py start celery-beats
```

* To check the status of SWIRL:

```
python swirl.py status
```

SWIRL will report the current running services, and their pid:

```
##S#W#I#R#L##1#0################################################################

Service: rabbitmq...RUNNING, pid:27434
Service: django...RUNNING, pid:27482
Service: celery-worker...RUNNING, pid:27515
Service: celery-beats...RUNNING, pid:27542

  PID TTY           TIME CMD
27434 ttys000    0:00.00 /bin/sh /opt/homebrew/sbin/rabbitmq-server
27482 ttys000    0:00.29 python manage.py runserver
27515 ttys000    0:01.05 /Users/sid/.pyenv/versions/3.9.2/bin/python /Users/sid/.pyenv/versions/3.9.2/bin/celery -A swirl_server worker --loglevel=info
27542 ttys000    0:00.60 /Users/sid/.pyenv/versions/3.9.2/bin/python /Users/sid/.pyenv/versions/3.9.2/bin/celery -A swirl_server beat -l INFO --scheduler django_celery_beat.schedulers:DatabaseScheduler
```

* To terminate services:

```
python swirl.py stop
```

* To restart services:

```
python swirl.py restart
```

```
python swirl.py restart celery-worker consumer
```

* To get help:

```
python swirl.py help
```

## Troubleshooting

Note that swirl.py writes the list of services and their associated pids to a file, .swirl. 

Here is an example of a .swirl file for a fully running system:

```
{"rabbitmq": 27434, "django": 27482, "celery-worker": 27515, "celery-beats": 27542}
```

This file is read by the status and stop commands. Note that both commands invoke ps -p with the pids
for the services to determine if they are actually running, and displays this information for you.

If you start or stop individual services, the .swirl file should only have the name and pid for running
services. 

In the event that the .swirl file is out of sync with the running processes, you may delete it, or edit it to match the
actual running processes. Be sure to manually delete any running processes. You can find them as follows:

On OS/X or Linux:

```
ps -ef | grep python
ps -ef | grep celery
ps -ef | grep rabbit
```

Note that there will be at least two rabbit processes, when killing them manually.

* When troubleshooting swirl.py be sure to look at logs/*.log. Live services will continue writing to the appropriately
named logfile. 

* If a service starts and then isn't running a short time later, check the log files there is likely an exception occuring.

* To change startup incantations for any service, or change the service names, 
edit the SWIRL_SERVICES variable at the top of swirl.py:

```
SWIRL_SERVICES = [
    {
        'name': 'rabbitmq',
        'path': 'rabbitmq-server'
    },
    {
        'name': 'django',
        'path': 'python manage.py runserver' # this might be different
    },
    {
        'name': 'celery-worker',
        'path': 'celery -A swirl_server worker --loglevel=info'
    },
    {
        'name': 'celery-beats',
        'path': 'celery -A swirl_server beat -l INFO --scheduler django_celery_beat.schedulers:DatabaseScheduler'
    }
]
```

Note that swirl.py starts the services in the order specified, but terminates the first service last - with a longer delay and using a group signal to shut down. It is intended to be used by rabbitmq.

# Manually Starting Services

The exact incantations to start the services varies by Operating System. 
The following sections present them along with the expected output.

[Mac OS/X or Linux](#mac-osx-or-linux) | [Microsoft Windows](#microsoft-windows)

<br/>

## Mac OS/X or Linux

Run each command shown below in a separate terminal window, in the directory where you installed SWIRL, 
e.g. swirl_server, in the order specified below.

*Don't* run these commands in the swirl_server subdirectory. 
They won't work anyway; if you aren't sure, check that manage.py is there.

1. RabbitMQ

```
cd swirl_server
rabbitmq-server
```

2. Setup Django

``` 
python manage.py makemigrations
python manage.py makemigrations swirl
python manage.py migrate
python manage.py collectstatic
```

3. Start Django Server

```
cd swirl_server
daphne swirl_server.asgi:application
```



:star: When Django is running [the front page should load...](http://localhost:8000/swirl/)

![SWIRL Front Page](./images/swirl_frontpage.png)

4. Start Celery Worker

```
cd swirl_server
celery -A swirl_server worker --loglevel=info 

```

5. Start Celery Beats 

You only need to star this if you want to use the [Search Expiration Service](#search-expiration-service). You don't need to start this service if you don't want to use it.

```
celery -A swirl_server beat -l INFO --scheduler django_celery_beat.schedulers:DatabaseScheduler
```

# Management Tools

## django console

Django has a built-in web UI for managing users, groups, crontabs, and more. 

![Django console ](./images/django_admin_console.png)

You can access it here anytime Django is running:

:star: http://127.0.0.1:8000/admin/ 

## django dbshell

Django has a built-in shell for managing the database. You can run it in the swirl_server directory as follows:

```
./manage.py dbshell
```

## Wiping the Database

```
python manage.py flush
```

All SWIRL objects will be deleted, once you confirm.

:warning: You must create a new [SWIRL Super User](#creating-a-swirl-super-user) after doing this. 

## sqlite-web

The open source sqlite-web project offers a solid web GUI!
 
```
pip install sqlite-web
sqlite_web my_database.db                   # makes it run locally http://127.0.0.1:8080/
sqlite_web --host 0.0.0.0 my_database.db    # run it on the lan
```

Don't forget to give it the path to db.sqlite3 in swirl_server when you invoke it. 

## RabbitMQ

Rabbit comes with a built-in [web-based management UI](http://localhost:15672/#/):

:star: http://localhost:15672/#/ 

<br/>

# Database Migration

If you change most anything in swirl/models.py, you will have to perform [database migration](https://docs.djangoproject.com/en/4.0/topics/migrations/).

Detailing this process is beyond the scope of this document. For the most part all you have to do is:

```
python swirl.py migrate
```

:star: For more information: [https://docs.djangoproject.com/en/4.0/topics/migrations/](https://docs.djangoproject.com/en/4.0/topics/migrations/)

* Migration is usually simple/easy if you are just adding fields or changing defaults 
* It's a good idea to delete existing data before doing anything drastic like changing the name of an id or relationship - use [sqlite-web](#sqlite-web)!
* If things go wrong, delete db.sqlite3, all /migrations/, then do python manage.py flush and then repeat this process. 

:warning: Don't forget to [Create a SWIRL Super User](#creating-a-swirl-super-user) after flushing the database!

# Configuring Django

There are many values you can configure in [swirl_server/settings.py](../swirl_server/settings.py). These include:

* Time Zone

```
TIME_ZONE = 'US/Eastern'
...
CELERY_TIMEZONE = "US/Eastern"
CELERY_TIME_ZONE = "US/Eastern"

```

* Language Settings

```
LANGUAGE_CODE = 'en-us'
```

The configuration for Celery-Beats is also here, in case you are using the [Search Expiration Service](#search-expiration-service):

```
CELERY_BEAT_SCHEDULE = {
    # Executes every hour
    'expire': { 
         'task': 'expirer', 
         'schedule': crontab(minute=0,hour='*'),
        },          
}
```

<br/>

# Configuring Celery, Beats & RabbitMQ

Celery is used to execute SWIRL federated search. It uses RabbitMQ as a result back-end for asynchronous operation. 
Both of these systems must be configured correctly.

:warning: Celery is configured in at least three locations. They must be the same! 

1. [swirl_server/celery.py](../swirl_server/celery.py)

```
app = Celery('swirl_server', backend='rpc://', ampq='amqp://guest:guest@localhost:5672//')
```

If this is setup correctly, you should see the backend setting appear when you run Celery from the command line:

```
> transport:   amqp://guest:**@localhost:5672//
- ** ---------- .> results:     rpc://
```

2. [Django Settings](../swirl_server/settings.py):
```
CELERY_BROKER_URL = 'amqp://guest:guest@localhost:5672//'
# Celery Configuration Options
CELERY_TIMEZONE = "US/Eastern"
CELERY_TIME_ZONE = "US/Eastern"
CELERY_TASK_TRACK_STARTED = True
CELERY_TASK_TIME_LIMIT = 30 * 60
CELERY_BEAT_SCHEDULE = {
    # Executes every hour
    'expire': { 
         'task': 'expirer', 
         'schedule': crontab(minute=0,hour='*'),
        },          
}
```

The settings.py file also has configuration for the [Search Expiration Service](#search-expiration-service).

# Security

## Creating a SWIRL Super User

Use the following incantation to create a super user:

```
python manage.py createsuperuser --email admin@example.com --username admin
```

If you already have an admin user, =change the password like this:

```
python manage.py changepassword admin
```

If you select a password that is too simple, Django will object. 
For more information see: [django-admin and manage.py](https://docs.djangoproject.com/en/4.0/ref/django-admin/)

## The Django Secret Key

In swirl_server/settings.py there is a config item for a SECRET_KEY. It's not really a big deal.
If you change it, active users will have to login again. That's it.

If you want to change the one that is in the repo, do this:

```
python -c "import secrets; print(secrets.token_urlsafe())"
```

## SWIRL User & Group Support

You can use Django's built-in authentication support, which adds User and Group objects, or implement your own. The following sections detail how to access these.

<br/>

| URL | Explanation |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| /swirl/users/      | List user objects; create a new one using the form at bottom |
| /swirl/users/id/ | Retrieve user object; destroy it using the delete button; edit it using the form at bottom  |

| URL | Explanation |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| /swirl/groups/      | List group objects; create a new one using the form at bottom |
| /swirl/groups/id/ | Retrieve group object; destroy it using the delete button; edit it using the form at bottom  |

You can edit these tables using [Django Console](#django-console):

![Django console user object](./images/django_admin_console_user.png)

For more information see: [User authentication in Django](https://docs.djangoproject.com/en/4.0/topics/auth/)

## Securing RabbitMQ

As shown in the previous section "Configuring Celery & RabbitMQ", the Celery configuration files specify the username and password of the RabbitMQ user to use when connecting. By default, it is set to guest:guest.

To secure RabbitMQ:

* Create a new RabbitMQ user with rights to access virtually, and an appropriately secure password
* Enter this in form username:password in [swirl_server/swirl_server/celery.py](../swirl_server/celery.py) and [swirl_server/swirl/tasks.py](../swirl/tasks.py)
* Restart Rabbit, Celery and Producer as described in the [Installation Guide](INSTALLATION_GUIDE.md#start-services)

# Troubleshooting

## Debug Mode

By default, SWIRL ships in production mode. 
To put Django into debug mode, modify [swirl_server/settings.py](../swirl_server/settings.py), changing:

```
DEBUG = False
```

...to...

```
DEBUG = True
```

Then restart django. Debug mode provides far more debugging information.

You can also configure the logger at invoked at the top of each module. For example, to turn logging up to debug, add the following
incantation after the line 'import logging as logger':

```
logger.basicConfig(level=logging.DEBUG)
```

:key: For more information about logging, see: [https://docs.python.org/3/howto/logging.html](https://docs.python.org/3/howto/logging.html)

## Log Information

All SWIRL services write log files in the logs folder under swirl_server. 

Here's what to expect in each:

| Logfile | Details | Notes | 
| ----------- | -------- | ----- |
| logs/rabbit.log | Contains infrastructural issues, not often useful | Advanced users try the [rabbitmq web UI](#1-rabbitmq) |
| logs/django.log | Contains the log of the django container, which includes all http activity API calls. | Not involved in federation |
| logs/celery-worker.log | Contains the log of celery taskss | Very involved in federation, look for detailed info regarding errors in search.status or partial results |
| logs/celery-beat.log | Contains the log of the celery beat service, which is only used by the [Search Expiration Service](#search-expiration-service) | Look here for issues with expiration not working | 

:key: From the SWIRL root directory, try running:

```
tail -f logs\*.log
```

This will show you the collected, latest output of all logs, continuously.

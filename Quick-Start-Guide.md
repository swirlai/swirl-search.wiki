![SWIRL Logo](https://github.com/sidprobstein/swirl-search/blob/main/docs/images/swirl_logo_notext_200.jpg)

## Assumptions

* Python 3.9 or later installed and runs when you type 'python' at the terminal
* Homebrew installed
* Pip installed

## Packages

```
brew update
brew install rabbitmq
```

```
pip install requests
pip install django
pip install django_restframework
pip install django-celery-beat
pip install django-rest-swagger
pip install Celery
pip install pika
pip install elasticsearch
pip install --upgrade jsonpath-ng
pip install pyyaml
pip install whitenoise
pip install daphne
pip install textblob
pip install spacy
python -m spacy download en_core_web_md
```

## Get SWIRL

```
git clone https://github.com/sidprobstein/swirl-search
```

## Setup SWIRL
```
python swirl.py setup
```

## Create Superuser

```
python manage.py createsuperuser --email admin@example.com --username admin
```

## Start SWIRL

```
python swirl.py start
```

## Feed SearchProviders

```
python scripts/swirl_load.py SearchProviders/google_pse.json -u admin -p password
```

## Browse to:

[http://localhost:8000/swirl/search?q=strategy](http://localhost:8000/swirl/search?q=strategy)

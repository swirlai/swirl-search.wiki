![SWIRL Logo](https://github.com/sidprobstein/swirl-search/blob/main/docs/images/swirl_logo_notext_200.jpg)

## Assumptions

* Python 3.9 or later installed and runs when you type 'python' at the terminal (not python3) or, via [venv](https://docs.python.org/3/library/venv.html) or [pyenv](https://github.com/pyenv/pyenv) etc
* Pip installed
* [Homebrew](https://brew.sh/) installed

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

## Download SWIRL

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

## Open Search API

[http://localhost:8000/swirl/search?q=strategy](http://localhost:8000/swirl/search?q=strategy)

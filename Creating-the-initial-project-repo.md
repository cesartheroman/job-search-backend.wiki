# Day 1 3/21

1. So I started by creating a directory named `job-search-app` then starting a virtual env with python:
    
    ```python
    python -m venv .venv
    ```
    
2. Then I activated the virtual environment by running:
    
    ```python
    source .venv/bin/activate
    ```
    
3. Once I had activated my virtual environment it was time to install Django:
    
    ```python
    python -m pip install Django
    ```
    
4. Once I had Django installed, I started my project by running:
    
    ```python
    django-admin startproject job_search_backend
    ```
    
5. I started the server to make sure everything was working up until now:
    
    ```python
    python manage.py runserver
    ```
    
6. I went ahead and created the repo and pushed my initial setup commits up to GitHub
    
    ```python
    git remote add origin https://github.com/cesartheroman/job-search-backend.git
    git branch -M main
    git push -u origin main
    ```
    
7. Once that the repo was actually set up, I created a new branch to start the PostgreSQL connection to Django. However, before I could start here, I got a familiar alert from GitGuardian that my Django secret key was expose and I needed to revoke my Django `SECRET_KEY`. So first, I came across the [[stack overflow solution](https://stackoverflow.com/questions/62925571/how-do-i-use-env-in-django)](https://stackoverflow.com/questions/62925571/how-do-i-use-env-in-django) of using an `.env` file where I needed to install `python-dotenv` and then import my secrets that way. After I had created the `.env` file and set up my vars there, I needed to actually generate a new secret key, I did this by checking out this [[stack overflow solution](https://stackoverflow.com/questions/41298963/is-there-a-function-for-generating-settings-secret-key-in-django)](https://stackoverflow.com/questions/41298963/is-there-a-function-for-generating-settings-secret-key-in-django) where I ran:
    
    ```python
    $ python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
    ```
    
8. Finally I was able to fix my errors and could go back to doing my postgres setup, but before I could do that GitGuardian wanted me to amend my previous commit that exposed the now revoked secret key:
    
    ```python
    git add job_search_backend/settings.py
    git commit --amend 
    git push --all --tags --force
    ```
    
9. Finally, I started going through the [[Django docs to setup postgres](https://docs.djangoproject.com/en/4.1/ref/databases/#postgresql-notes)](https://docs.djangoproject.com/en/4.1/ref/databases/#postgresql-notes), but it seemed a bit odd and not super detailed since it wanted me to use two files `.pg_service.conf` and `.my_pgpass` but I wasn’t sure where I needed to actually to have these files and why. So I started looking around at other tutorials and they seemed a bit more straightforward. Eventually I found this [[Docker samples page](https://docs.docker.com/samples/django/)](https://docs.docker.com/samples/django/) that had a link to a [[github repo that setup postgres with Docker compose](https://github.com/docker/awesome-compose/tree/master/official-documentation-samples/django/)](https://github.com/docker/awesome-compose/tree/master/official-documentation-samples/django/).
10. FINALLY I GOT THIS UP AND RUNNING! So a lot of my headaches stemmed by installed the “beginner-friendly” version of the `psycopg2` binary that’s needed for Postgres. However, this required that I build my containers using the `linux/amd64` builds but I kept getting errors there too. 
    
    [[Forcing docker to use linux/amd64 platform by default on macOS](https://stackoverflow.com/questions/65612411/forcing-docker-to-use-linux-amd64-platform-by-default-on-macos/69636473#69636473)](https://stackoverflow.com/questions/65612411/forcing-docker-to-use-linux-amd64-platform-by-default-on-macos/69636473#69636473)
    
    [[Docker: image was found but does not match the specified platform (attempting to build amd64 on Apple M1)](https://stackoverflow.com/questions/72985536/docker-image-was-found-but-does-not-match-the-specified-platform-attempting-to)](https://stackoverflow.com/questions/72985536/docker-image-was-found-but-does-not-match-the-specified-platform-attempting-to)
    
    [[docker pull --platform=linux/arm64 silently falls back to linux/amd64 image · Issue #5625 · docker/for-mac](https://github.com/docker/for-mac/issues/5625)](https://github.com/docker/for-mac/issues/5625)
    
    [[How can I solve Postgresql SCRAM authentication problem?](https://stackoverflow.com/questions/62807717/how-can-i-solve-postgresql-scram-authentication-problem)](https://stackoverflow.com/questions/62807717/how-can-i-solve-postgresql-scram-authentication-problem)
    
11. However, I still can’t get it to work with actually connecting with Postgres, but it might be because of the order I’m following in the tutorials, let’s see if that’s right.
12. Looks like to actually get this to work, I need to build the image first before trying to use `docker compose -f docker-compose.yml up --build` for whatever reason. But when I use `compose up` again, everything works!!!! UGHHHHH
13. Never-mind it still didn’t work, I think what will be the easiest is simply to start over from scratch and build out the docker compose and dockerfiles first and then start my django app from that build context like in the tutorial. Let’s see if that works

# Day 2 3/22

1. Ok resetting, everything I needed to understand what was going on with the `python-dotenv` package since it wasn’t working either. This is what I was doing:
    
    ```python
    import os
    from dotenv import load_dotenv
    
    load_dotenv()
    
    MY_ENV_VAR = os.getenv('MY_ENV_VAR')# wrong!
    MY_ENV_VAR = os.environ.get('MY_ENV_VAR') # RIGHT
    ```
    
    THEN I DID SOME MORE COMPLICATED SHIT AND WENT TO FIX THE WSGI FILE AND THE [[MANAGE.PY](http://manage.py/)](http://MANAGE.PY) FILE BUT NONE OF THAT MATTER BECAUSE EVERYTHING WAS FIXED BY JUST USING THE `os.environ.get()` function signature instead. UGHGHGHGHGHGHGHGGHHG. The load_env() docs were terrible, but maybe it’s cause I was already tilted, idk
    
2. Ok so now at least the env variables are being loaded in properly. Alright now let’s try to setup our github repo so I can begin making commits. Successfully connected the repo and had a little kurfuffle with the `db.sqlite3` file not being ignored but I simply added the `*.sqlite3` to my `.gitignore` file. 
3. I FINALLY DOCKERIZED IT! Well no Postgres just yet, but I at least did:
    1. Built the image for my simple Django app with the dependencies, without using docker compose, just a simple dockerfile:
        
        ```python
        FROM python:3.10-alpine
        
        WORKDIR /job_search_backend
        
        COPY requirements.txt requirements.txt
        
        RUN pip install --upgrade pip -r requirements.txt
        
        COPY . .
        
        CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
        ```
        
    2. Ok so I tried it without the last param in `CMD` `0.0.0.0:8000` and it didn’t work lol. So back to adding it. I also tried using the `EXPOSE 8000` and it didn’t work either, so def need that last param.
    3. Once the image was built I ran `docker run -d -p 8000:8000 job-search-backend` and it WORKED!
    4. I also published the [[image to the Docker registry](https://hub.docker.com/repository/docker/cesartheroman/job-search-backend/general)](https://hub.docker.com/repository/docker/cesartheroman/job-search-backend/general)
4. Not really sure how this will work with Docker compose but we’ll see

# Day 3 3/23

1. Alright, so today I have 2 goals: 
    1. Integrate Postgres with my the Django app
    2. Use Docker Compose to spin up my container instead of building, pulling, and running it.
2. Let’s start with integrating Postgres:
    1. So I saw I had Postgres 14 installed, which I’m sure would be completely fine, but I wanted to use the latest, which is v15, so i ran `brew install postgres@15`
    2. However, I noticed that when I ran `psql --version` I would still get v14 to pop up. I looked up how to switch versions, but that would require me to login and switch versions once inside the `psql` prompt, which I didn’t necesarrily want to do since I didn’t plan to use v14 at all, and thought that if I simply uninstalled v14, I would be set.
    3. Of course it didn’t work like that lol. Now that I checked the version again I got the following error: 
        
        ```python
        psql: error: connection to server on socket "/tmp/.s.PGSQL.5432" failed: No such file or directory
        ```
        
    4. Which didn’t make sense cause I 100% had v15 installed. So I found this [[StackOverflow solution](https://stackoverflow.com/questions/65926868/postgresql-error-in-psql-command-not-found-in-zsh-mac)](https://stackoverflow.com/questions/65926868/postgresql-error-in-psql-command-not-found-in-zsh-mac). However, I didn’t necessarily do that, I did something similar, but based on my command of reinstalling v15
        
        ```python
        Editing .zshrc
        
        echo 'export PATH="/opt/homebrew/opt/postgresql@15/bin:$PATH"' >> ~/.zshrc
        ```
        
    5. That finally did it! So now that that was solved, let’s run it! `brew services start postgresql` but got an error, looks like this is because each versioned formula has an unversioned alt that is not working properly. Seems the solution is to ignore and run it with the version explicitly— which worked! `brew services start postgresql@15`
    6. From here I’ll be using the [[Postgres Docs](https://www.postgresql.org/docs/15/tutorial-accessdb.html)](https://www.postgresql.org/docs/15/tutorial-accessdb.html) to also guide me but probs won’t be relying on them exclusively. Ok, some stuff was funky, so I decided to simply uninstall and reinstall my Postgres [[following the steps in this blog](https://blog.testdouble.com/posts/2021-01-28-how-to-completely-uninstall-homebrew-postgres/)](https://blog.testdouble.com/posts/2021-01-28-how-to-completely-uninstall-homebrew-postgres/)
        
        ![Screenshot 2023-03-23 at 10.25.49 AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f58a6dc2-9d2e-43e7-9cba-94685258d37a/Screenshot_2023-03-23_at_10.25.49_AM.png)
        
    7. OK now I’ve been able to login useing `psql postgres` from there I created the role `postgres` with: `CREATE ROLE postgres WITH SUPERUSER CREATEROLE CREATEDB REPLICATION BYPASSRLS;`
    8. Then I created a test db: Ok so I would try to login as the postgres user I had created and tried to create dbs from there but they would always show up as owned by my root user: `davidroman` finally got it to work and realized there’s a [whole page dedicated to the client `psql`](https://www.postgresql.org/docs/current/app-psql.html) app which is what I’ve been using without necessarily knowing so. Regardless, finally was able to create a db owned by the postgres user called postgres using : `psql -d pgtest -U postgres` where `-d` is the db to use, and `-U` is the user to login with
    9. OKAY DID I JUST CONNECT?! So I edited the `[settings.py](http://settings.py)` file’s `DATABASE` object to look like the below, pulling in the env vars from my `.env` file:
        
        ```python
        DATABASES = {
            # 'default': {
            #     'ENGINE': 'django.db.backends.sqlite3',
            #     'NAME': BASE_DIR / 'db.sqlite3',
            # }
            'default': {
                'ENGINE': os.environ.get("POSTGRES_ENGINE"),
                'NAME': os.environ.get("POSTGRES_DATABASE"),
                'USER': os.environ.get("POSTGRES_USER"),
                'PASSWORD': os.environ.get("POSTGRES_PASSWORD"),
                'HOST': os.environ.get("POSTGRES_HOST"),
                'PORT': '',
            }
        }
        ```
        
        ```python
        # .env file
        DJANGO_SECRET_KEY = 'django-insecure-g=rqa2bhg6ymz*ibt=&oezggdg3)r!*+e77n437o+vrog3j%x5'
        DEBUG=1
        DJANGO_ALLOWED_HOSTS='localhost 127.0.0.1'
        POSTGRES_ENGINE='django.db.backends.postgresql_psycopg2'
        POSTGRES_DATABASE='pgtest'
        POSTGRES_USER='postgres'
        POSTGRES_PASSWORD='postgres'
        POSTGRES_HOST='localhost'
        POSTGRES_PORT=5432
        ```
        
    10. HOLY CRAP IT FINALLY WORKS! So all I did was follow the steps in this [[blog to do a simple connection to my local instance of Postgres](https://djangocentral.com/using-postgresql-with-django/)](https://djangocentral.com/using-postgresql-with-django/). I’m not entirely sure what was the difference here, other than using this line: `POSTGRES_ENGINE='django.db.backends.postgresql_psycopg2'` where previously I had only used without the _psycopg2. Let’s try it without it. Hmm, didn’t change anything when I deleted it. Weird. 
3. Now that I’ve connected Postgres with my app, I comitted my changes, pushed, and merged into our `main` branch. Next up will be creating a `docker-compose` file to spin up our container that way. This is what gave me super headaches last time. Let’s see how it goes.
    1. One thing that I came across in build my compose file was how to load my `.env` vars. Based on the docs, I should be able to add the `env_file` property, let’s see how it goes. UPDATE: So it looks like 
    2. Also, was looking into the format of the volumes for [[postgres and according to the docs](https://hub.docker.com/_/022689bf-dfd8-408f-9e1c-19acac32e57b)](https://hub.docker.com/_/022689bf-dfd8-408f-9e1c-19acac32e57b), the default location for the data volumes is `/var/lib/postgresql/data` so I include that in my `volumes` def.
    3. OK so I think i finished the `docker-compose` file and when I went to build it by using `docker compose up --build` I got the following error:  
        
        ❯ docker compose up --build
        open /Users/davidroman/.docker/buildx/current: permission denied
        
        ![Screenshot 2023-03-23 at 12.38.40 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ba895b1a-5aed-4285-ba8a-26b703cc5c4b/Screenshot_2023-03-23_at_12.38.40_PM.png)
        
        Which is a similar error I was getting the first day I was trying to do this. 
        
        LETS FUCKING GOOOOOOOOO!!!!! I FIGURED IT OUT! AFTER CONTINUOUS ERROS THAT DJANGO COULDN’T CONNECT TO POSTGRES ALL I HAD TO DO WAS EDITE MY `[SETTINGS.PY](http://SETTINGS.PY)` FILE AND CHANGE THE HOST TO THE NETWORK NAME I USED IN MY DOCKER COMPOSE FILE!!!!!!UGHGGGHHGHGHG
        
        ```python
        # Dockerfile
        FROM python:3.9-alpine
        
        ENV PYTHONDONTWRITEBYTECODE=1
        
        ENV PYTHONUNBUFFERED=1
        
        WORKDIR /job_search_backend
        
        COPY requirements.txt requirements.txt
        
        RUN pip install -r requirements.txt
        
        COPY . .
        ```
        
        ```python
        # docker-compose.yaml
        version: '3.9'
        
        services:
          web:
            build:
              context: .
            command: python manage.py runserver 0.0.0.0:8000
            volumes:
              - ./:/job_search_backend
            ports:
              - 8000:8000
            environment:
              POSTGRES_USER: ${POSTGRES_USER}
              POSTGRES_DB: ${POSTGRES_DATABASE}
              POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
            depends_on:
              - postgresdb
        
          postgresdb:
            image: postgres:15.2-alpine
            volumes:
              - postgres_data:/var/lib/postgresql/data
            environment:
              POSTGRES_USER: ${POSTGRES_USER}
              POSTGRES_DB: ${POSTGRES_DATABASE}
              POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
        
        volumes:
          postgres_data:
        ```
        
        ```python
        # .env
        DJANGO_SECRET_KEY = 'django-insecure-g=rqa2bhg6ymz*ibt=&oezggdg3)r!*+e77n437o+vrog3j%x5'
        DEBUG=1
        DJANGO_ALLOWED_HOSTS='0.0.0.0 [::1]'
        POSTGRES_ENGINE='django.db.backends.postgresql'
        POSTGRES_USER='postgres'
        POSTGRES_DATABASE='pgtest'
        POSTGRES_PASSWORD='postgres'
        POSTGRES_HOST='postgresdb'
        ```
        
    4. Ok now I tried to apply the migrations since that’s why I get next after successfully build and running my container but got a new error:
        
        ```python
        File "/Users/davidroman/Documents/Coding/Projects/job-search-backend/.venv/lib/python3.11/site-packages/django/db/backends/postgresql/base.py", line 28, in <module>
            raise ImproperlyConfigured("Error loading psycopg2 module: %s" % e)
        django.core.exceptions.ImproperlyConfigured: Error loading psycopg2 module: No module named 'psycopg2.extensions'
        ```
        
    5. This is where I might need to add the `_psycopg2` back into my `[settings.py](http://settings.py)` file that I deleted earlier. OK I SOLVED IT! I NEEDED TO RUN MY LOCAL INSTANCE OF POSTGRES TO MAKE THE MIGRATIONS LOCALLY. THAT MEANT DELETING THE `POSTGRES_HOST` IN MY `.env` file but I’ll need to switch it back for use with Docker
    6. LETS GOOOOOO FINALLLY!!!!!!! EVERYTHING WORKS!!!!!!! Needed to change the `requirements.txt file` to include the `psycopg2-binary` instead of the non binary one.
        
        ```python
        Django==4.1.7
        python-dotenv==1.0.0
        psycopg2-binary==2.9.5
        ```
        
    7. Pushed my changes and everything seems to work!
    8. Also turns out I needed to use `sudo docker compose up` cause I was within the virtual env in python.

## Adding a simple test API Route:

I’ll be using the [[Dango Rest Frameworkj](https://www.django-rest-framework.org/tutorial/quickstart/)](https://www.django-rest-framework.org/tutorial/quickstart/) which I used during my react_django tutorial. This seems to be what Express is to Node. Might be a loose comparison, but that’s what this reminds me of.

So I went ahead and installed `pip install djangorestframework django-cors-headers` because we were getting some CORS errors when making a request from the React front end. I had to make some changes to our `[settings.py](http://settings.py)` file that ended up being:

```python
INSTALLED_APPS = [
    ...
    'corsheaders',
    'rest_framework',
    'restapi'
]

MIDDLEWARE = [
    ...
    'corsheaders.middleware.CorsMiddleware'
]

CORS_ORIGIN_WHITELIST = [
     'http://localhost:8080'
]
```

Once that was done I went ahead and created a new Django “app” by running `django-admin startapp restapi` to create our `restapi` directory. This is where our routes and server logic will live.

From here the tutorial tells me to make a super admin by running `python manage.py createsuperuser --email admin@example.com --username admin` with a password of `admin`. We’ll apparently authenticate later with this user

### Serializers

Last we created some serializers in our newly created `restapi` directory in a file called `[serializers.py](http://serializers.py)` : We’ll use this for data representations

```python
from django.contrib.auth.models import User, Group
from rest_framework import serializers

class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ['url', 'username', 'email', 'groups']

class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ['url', 'name']
```

### **********Views**********

Now that we’ve migrated our db, established a superuser and built out our serializations, we can start on the Views:

```python
# restapi/serializers.py

from django.shortcuts import render
from django.contrib.auth.models import User, Group
from rest_framework import viewsets, permissions
from restapi.serializers import UserSerializer, GroupSerializer

# Create your views here.
class UserViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows users to be viewed or edited
    """
    queryset = User.objects.all().order_by('-date_joined')
    serializer_class = UserSerializer
    permission_classes = [permissions.IsAuthenticated]

class GroupViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows groups to be viewed or edited.
    """
    queryset = Group.objects.all()
    serializer_class = GroupSerializer
    permission_classes = [permissions.IsAuthenticated]
```

According to the docs, rather that writing multiple views, we’re grouping together all common behavior into classed called `ViewSets` cause we can easily break these down into individual views if needed, but for now keeps it organized and concise. 

### URLs

Let’s wire up the API URLs now. In our `job_search_backend/urls.py` file:

```python
from django.contrib import admin
from django.urls import path, include
from rest_framework import routers
from restapi import views

router = routers.DefaultRouter()
router.register(r'users', views.UserViewSet)
router.register(r'groups', views.GroupViewSet)

# Wire up our API using automatic URL routing
# Additionally, we include login URLs for the browsable API

urlpatterns = [
    path('', lambda request: redirect('api/', permanent=True)),
    path('api/', include(router.urls)),
    path('api-auth/', include('rest_framework.urls', namespace='rest_framework')),
    path('admin/', admin.site.urls)
]
```

Also ran into a an error that my restapi module wasn’t actually a module. I made sure everything was correctly wired up in my `[settings.py](http://settings.py)` file so I wasn’t understanding what was going on. Turns out the way the tutorial was importing things was breaking my stuff. They were doing `from tutorial.quickstart.serializers`  which made my code look like `from job_search_backend.restapi` all it needed to be was `from restapi import ...` also I was import the `serializers.HyperlinkedModelSerializer` incorrectly as `serializer.HyperlinkedSerializer` which is why I was also getting errors.

After dealing with the errors, everything was all good again! Since we’re using viewsets instead of views, we can automatically generate the URL conf for our API by simply registering the viewsets with a router class

If we need more control over the API URLs we can simply drop down to using regular class-based views, and writing the URL conf explicity. **********************************************************************Need to learn a bit more about this to actually understand what’s going on here.********************************************************************** 

Also we include the default login and logout views for use with the browsable API. Optional but useful if API requires auth. 

### Pagination

To allow pagination, we add this to our `[settings.py](http://settings.py)` file:

```python
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10
}
```

### Testing API

It works! Running `python manage.py runserver` gets our server up and running and making a request to `localthost:8000/api` returns us info!

```python
http -a admin:password123 http://127.0.0.1:8000/users/

HTTP/1.1 200 OK
...
{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "email": "admin@example.com",
            "groups": [],
            "url": "http://localhost:8000/users/1/",
            "username": "paul"
        },
    ]
}
```

[[awesome-compose/official-documentation-samples/django at master · docker/awesome-compose](https://github.com/docker/awesome-compose/tree/master/official-documentation-samples/django/)](https://github.com/docker/awesome-compose/tree/master/official-documentation-samples/django/)

[[Dockerizing Django with Postgres, Gunicorn, and Nginx](https://testdriven.io/blog/dockerizing-django-with-postgres-gunicorn-and-nginx/)](https://testdriven.io/blog/dockerizing-django-with-postgres-gunicorn-and-nginx/)

[[Services top-level element](https://docs.docker.com/compose/compose-file/05-services/#env_file)](https://docs.docker.com/compose/compose-file/05-services/#env_file)

[[Postgres - Official Image | Docker Hub](https://hub.docker.com/_/022689bf-dfd8-408f-9e1c-19acac32e57b)](https://hub.docker.com/_/022689bf-dfd8-408f-9e1c-19acac32e57b)

[[How to make PostgresQL use environment variables from .env file after re-creating the container (without removing the volume)](https://stackoverflow.com/questions/59390694/how-to-make-postgresql-use-environment-variables-from-env-file-after-re-creatin#59398448)](https://stackoverflow.com/questions/59390694/how-to-make-postgresql-use-environment-variables-from-env-file-after-re-creatin#59398448)

[[How to install psycopg2 with pg_config error?](https://stackoverflow.com/questions/35104097/how-to-install-psycopg2-with-pg-config-error#46877364)](https://stackoverflow.com/questions/35104097/how-to-install-psycopg2-with-pg-config-error#46877364)

[[Django connection to postgres by docker-compose](https://stackoverflow.com/questions/42811727/django-connection-to-postgres-by-docker-compose#42811921)](https://stackoverflow.com/questions/42811727/django-connection-to-postgres-by-docker-compose#42811921)

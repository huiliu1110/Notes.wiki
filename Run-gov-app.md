* Step 1

<strong>Open your terminal</strong>, <i>hit [command] + [space], type `terminal`, hit [Enter]</i>.

<strong>Go to `dev` folder</strong>, <i>`cd dev`</i>.

* Step 2

<strong>Go to `primer-core` folder</strong>, <i>`cd primer-core`</i>.

<strong>Pull latest code</strong>, <i>`git pull origin master`</i>.

<strong>Run command</strong>, <i>`workon gov-app`</i>.

<strong>Run command</strong>, <i>`pip install -r requirements.txt`</i>.

<strong>Run command</strong>, <i>`python setup.py install`</i>.

* Step 3

<strong>Go to `dev` folder again</strong>, <i>`cd ..`</i>.

<strong>Go to `datamancer` folder</strong>, <i>`cd datamancer`</i>.

<strong>Run command</strong>, <i>`docker-compose build`</i>.

<strong>Run command</strong>, <i>`docker-compose down`</i>.

<strong>Run command</strong>, <i>`docker-compose up -d`</i>.

* Step 4

<strong>Open a new terminal tab</strong>, <i>hit [command] + [t]</i>.

<strong>Go to `dev` folder again</strong>, <i>`cd ..`</i>.

<strong>Go to `gov-app` folder</strong>, <i>`cd gov-app`</i>.

<strong>Pull latest code</strong>, <i>`git pull origin master`</i>.

<strong>Run command</strong>, <i>`workon gov-app`</i>.

<strong>Run command</strong>, <i>`PRIMER_EXT_HOME=opt/ GOV_ELASTICSEARCH_HOST=localhost:9100 python user_app_run.py`</i>.

* Step 5

<strong>Open a new terminal tab</strong>, <i>hit [command] + [t]</i>.

<strong>Run command</strong>, <i>`workon gov-app`</i>.

<strong>Run command</strong>, <i>`PYTHONPATH=. PRIMER_EXT_HOME=opt/ GOV_ELASTICSEARCH_HOST=localhost:9100 python scripts/user_app_write_job.py --name hui --passwd hui`</i>.

<strong>Run command</strong>, <i>`PRIMER_EXT_HOME=opt/ GOV_ELASTICSEARCH_HOST=localhost:9100 python worker_run.py --max-num-workers=1`</i>.

* Step 6

<strong>Open a new terminal tab</strong>, <i>hit [command] + [t]</i>.

<strong>Run command</strong>, <i>`workon gov-app`</i>.

<strong>Run command</strong>, <i>`PYTHONPATH=. PRIMER_EXT_HOME=opt/ GOV_ELASTICSEARCH_HOST=localhost:9100 python scripts/user_app_write_job.py --name hui --passwd hui --term "google"`</i>.

* Step 7

<strong>Open a new terminal tab</strong>, <i>hit [command] + [t]</i>.

<strong>Go to `ui` folder</strong>, <i>`cd ui`</i>.

<strong>Run command</strong>, <i>`npm start`</i>.

* Step 8

<strong>Open browser</strong>, <i>`localhost:3000`</i>.

USERNAME: hui, PASSWORD: hui


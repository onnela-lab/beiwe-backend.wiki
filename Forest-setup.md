1. Update the servers to the most recent version of the code.
    1. Update the webservers by pulling the current version of the code to your local machine, and from your local machine, run `eb deploy`.
    2. Update the worker server by SSHing into it and running `up`.
2. When SSHed into the worker server, `cd` into the `~/beiwe-backend` directory and run `pip install -r requirements_data_processing.txt`.  This will install Forest through Pip.
3. Copy the file `/beiwe-backend/cluster_management/pushed_files/install_celery_worker.sh` into the server's ~/ directory (this file already exists in the server's ~/ directory, but you need to update it. Then run that file (`$ ~/install_celery_worker.sh`)
4. Run `sudo processing-restart`
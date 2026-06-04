# task-ansible

You are required to start a new container with Debian:13 as a CI pipeline.
After running the container you need to configure the environment with the development tools and libraries:
- Build-essentials
- Python3
- Python-pip
- Pipx
- Sshpass
- Python-flask
- Python-black
- Pipenv or poetry or hatch
- Psycopg2-binary

After configuring the environment, the user who triggers the pipeline needs to get access with their credentials (username, password or ssh-key), which you can mock.

Note:
You may use the already working Jenkins user docker-compose environment.

server = ec2-user@devops.erickfreitas.dev
project_path = ${shell basename ${shell pwd}}

rsync:
	rsync -avz . -e "ssh -i ~/.ssh/weeps.pem" ${server}:${project_path}

setup: rsync
	ssh -i ~/.ssh/weeps.pem $(server) "cd ~/$(project_path) &&\
	touch acme.json &&\
	chmod 600 acme.json &&\
	docker-compose up -d"

	
deploy: rsync
	ssh -i ~/.ssh/weeps.pem $(server) "cd $(project_path) && docker-compose down && docker-compose up -d"


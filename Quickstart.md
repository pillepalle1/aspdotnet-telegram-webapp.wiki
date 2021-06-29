# Quickstart


### Step 0: Preparation

Once you have installed the template and created your project as described in
[Template.md](Template.md), configure the project **properly by editing the file `.env`**.

### Step 1: Obtain certificates

As described in [Architecture.md](Architecture.md), certificates are required for Nginx to start
while Certbot requires Nginx running to obtain these. A classical deadlock. We
obtain the initial certificates by issuing

```
docker-compose -f docker-compose.init.yml up
```

and observerving the output to check for any mistakes. For letsencrypt to issue
the certificates, the project **must be running on the server it is going to be
deployed on**.

Once the certificates have been obtained, terminate the setup by pressing CTRL+C
and verify by confirming that the folder `.vol/letsencrypt` contains the desired
certficates.

### Step 2: Launch project

There should be no further configuration required. The project can be started by
simply invoking

```
docker-compose -f docker-compose.development.yml up -d
```

Alternatively the build targets `make dev` and `make prod` can be used. See 
`src/makefile` for details.

```
make dev
docker-compose up -d
```

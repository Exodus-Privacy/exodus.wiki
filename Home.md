# Welcome to the εxodus wiki!

## Infrastructure (*44 euros/month*)

### Reverse proxy (*3 euros/month*)
Running:
* `nginx`

on:
* CPU: 2 cores
* RAM: 2 GB
* Disk: 50GB

### Front-end (_6 euros/month_)
Running:
* `varnish`
* `gunicorn`

on: 
* CPU: 4 cores
* RAM: 4 GB
* Disk: 50GB

### Back-end (_12 euros/month + 5 euros/month for storage_)
Running:
* `postgresql`
* `minio`
* `rabbitmq`
* `εxodus worker`

on:
* CPU: 4 cores
* RAM: 8 GB
* Disk: 250 GB

### Staging - 3 servers (_18 euros/month_)
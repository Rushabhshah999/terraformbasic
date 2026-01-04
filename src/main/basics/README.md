# Terraform Basics

Learn how the basic workflow of Terraform works without
needing a cloud account.

C:\Projects\terraform-basics\src\main\basics>curl -s localhost:8200/v1/sys/health
{"initialized":true,"sealed":false,"standby":false,"performance_standby":false,"replication_performance_mode":"disabled","replication_dr_mode":"disabled","server_time_utc":1767532305,"version":"1.17.1","enterprise":false,"cluster_name":"vault-cluster-aa862484","cluster_id":"42e990f4-a3ed-be2c-8534-20939f78ed96","echo_duration_ms":0,"clock_skew_ms":0,"replication_primary_canary_age_ms":0}

C:\Projects\terraform-basics\src\main\basics>docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS              PORTS                    NAMES
64e23fa5ef8f   0ba7c9c2922b   "docker-entrypoint.s…"   About a minute ago   Up About a minute   0.0.0.0:8200->8200/tcp   terraform-basics-vault


terraform apply

terraform state show docker_container.vault

terraform show
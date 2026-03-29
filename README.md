# Synapse Homeserver Ansible Setup

This is my setup for a **Synapse Matrix Homeserver** with `docker compose`, *Postgres*, *Caddy* and `Ansible`. 

Check the `inventory-example.yaml` file. Copy this file and insert your own data.


Before you start:

    - create a DNS record
    - install docker on the server
    - open 80 and 443 on the FW

To deploy it use `ansible-playbook -i inventory.yml playbook.yaml`.

## Passwords
Use this cmd to get nice passwords. 
```bash
openssl rand -base64 32
```

# Create a new user
The initial setup comes without a user. Generate one with this cmd:
Make sure the container is running
```bash
docker exec -it synapse-synapse-1 register_new_matrix_user http://localhost:8008 -c /data/homeserver.yaml
```


# Federation test
Federation isnt working yet even thou the [Federation tester](https://federationtester.matrix.org/) says that everything is fine. No clue yet.



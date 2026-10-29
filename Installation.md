## Requirements
- Hardware (minimum): 2 CPU, 4 GB RAM (16 GB if using a local Elasticsearch instance), 20 GB Disk
- Operating system: a current version of Ubuntu or Debian (recommended); Fedora Centos RHEL, Alma Linux, Rocky Linux and OpenSUSE _should_ also work
- Software: sudo, git

To extract attack data from a T-Pot, GreedyBear needs access to its Elasticsearch instance. In `docker/env_file`, set the variable `ELASTIC_ENDPOINT` with the URL of your Elasticsearch T-Pot.

_Available from version >= 3.6.3_: Elasticsearch is optional. If `ELASTIC_ENDPOINT` is not set, GreedyBear still starts, but the Elasticsearch-dependent features (T-Pot extraction and honeypot monitoring) are disabled. This is useful if you only ingest data through the [Event Ingestion API](./Usage#event-ingestion).

In the T-Pot classic installation, Elasticsearch is not exposed externally. If you want your GreedyBear instance to connect to it, you must change this and expose it externally.

To do that, change the main `docker-compose.yml` of the T-Pot in the `elasticsearch` section:
```code
    ports:
      - "64298:9200" # instead of "127.0.0.1:64298:9200"
```

Obviously, you should have already configured your T-Pot to avoid generic access to ports higher than 64000 (like stated in the [official doc](https://github.com/telekom-security/tpotce/tree/master?tab=readme-ov-file#system-placement))

**Note:** GreedyBear assumes that the network between GreedyBear and T-Pot is trusted. Currently, neither connection is protected against an attacker intercepting the traffic.   


## Installation

Start by cloning the project:

```bash
# clone the GreedyBear project repository
git clone https://github.com/GreedyBear-Project/GreedyBear
cd GreedyBear/
```

Initialize GreedyBear. This process checks system requirements, installs the required packages, checks out the appropriate git branch, and generates environment files:

```bash
# Production environment with HTTP and external T-Pot Elasticsearch
./gbctl init --elastic-endpoint http://tpot-host:64298
```

The `--elastic-endpoint` option can be omitted if you do not want to connect GreedyBear to a T-Pot.


### Configuration

After the initialization has finished, your GreedyBear instance is already runnable. However you should consider checking and filling the `docker/env_file`, which contains all important configuration options for the GreedyBear instance. The only mandatory option is the `DJANGO_SECRET`, a secret for cryptographic signing. It will be populated by `gbctl up` if it has not been set explicitly. Other than that, we recommend to populate at least the Email settings:

- `DEFAULT_FROM_EMAIL`: email address used for automated correspondence from the site manager (example: `noreply@mydomain.com`)
- `DEFAULT_EMAIL`: email address used for correspondence with users (example: `info@mydomain.com`)
- `EMAIL_HOST`: the host to use for sending email with SMTP
- `EMAIL_HOST_USER`: username to use for the SMTP server defined in EMAIL_HOST
- `EMAIL_HOST_PASSWORD`: password to use for the SMTP server defined in EMAIL_HOST. This setting is used in conjunction with EMAIL_HOST_USER when authenticating to the SMTP server.
- `EMAIL_PORT`: port to use for the SMTP server defined in EMAIL_HOST.
- `EMAIL_USE_TLS`: whether to use an explicit TLS (secure) connection when talking to the SMTP server, generally used on port 587.
- `EMAIL_USE_SSL`: whether to use an implicit TLS (secure) connection when talking to the SMTP server, generally used on port 465.

### Monitoring Configuration
To receive messages about errors occurring at the instance, it is also recommended to use one of the monitoring options:

- `SLACK_TOKEN`: Slack token of your Slack application that will be used to send/receive notifications
- `DEFAULT_SLACK_CHANNEL`: ID of the Slack channel you want to post the message to
- `NTFY_URL`: URL of a ntfy topic to receive error alerts

### T-Pot Payload Configuration
If you are running a [T-Pot payload server](https://github.com/GreedyBear-Project/tpot-payload-server), GreedyBear can download the payloads its honeypots captured:

- `TPOT_PAYLOAD_SERVER_URL`: URL of the payload server (example: `https://tpot.example.com:64299`). If not set, payload extraction is disabled.
- `TPOT_PAYLOAD_SERVER_API_KEY`: optional API key for authenticating against the payload server.
- `MAX_QUARANTINE_SIZE_GB`: maximum disk usage of the quarantine directory. Payload downloads are paused when this limit is reached. (default: `5`) The metadata of payloads that could not be downloaded is still stored and reaching the limit is logged as an error.

The stored payloads are accessible through the [Payloads API](./Usage#payloads-api).

## Start the Application

```bash
# Start all services
./gbctl up
```

Now the app is running on http://localhost:80 . You can always check its status or take a look at the logs:


```bash
# Check the status of relevant containers
./gbctl health
# Check the docker logs
./gbctl logs
# Check the application logs
./gbctl logs app
```

Next, create a Django superuser. The Django superuser can enable/disable the extraction of source IPs for specific honeypots from the Django Admin Interface.

```bash
# Create a Django superuser
./gbctl create-admin
```

To shut down the application, run:
```bash
# Stop all services
./gbctl down
```

## Elasticsearch Compatibility
GreedyBear leverages a [python client](https://elasticsearch-py.readthedocs.io/en/v9.5.1) for interacting with Elasticsearch which requires to be at the exact major version of the related T-Pot Elasticsearch instance.
This means that there could be problems if those versions do not match.

The current version of the client installed is the 9.5.1 which allows running T-Pot version >= 24.04.1 without any problems (we regularly check T-Pot releases but we could miss one or two here).


## Update and Re-build

### Rebuilding the project / Creating custom docker build

If you make some code changes and you like to rebuild the project, make sure that your `.env` file has a `COMPOSE_FILE` variable which mounts the `docker/local.override.yml` compose file. You can also run `./gbctl init --dev` to achieve this. With the `docker/local.override.yml` mounted, run:

```bash
./gbctl build # Build the new docker image
./gbctl up # Start all services
```

### Update to the most recent version

Since GreedyBear version 3.1.0 you can update your instance by running in your GreedyBear directory:
```bash
./gbctl update
```

To update manually you have to follow these steps:

```bash
$ git pull # pull new repository changes
$ docker compose pull # pull new docker images
$ docker compose down # stop and destroy the currently running GreedyBear containers
$ docker compose up # restart the GreedyBear application
```

**Note**: A bug was introduced in GreedyBear version 2.0.0 and fixed in version 3.0.1. If you are running any version between 2.0.0 and 3.0.0 and pull the latest PostgreSQL Docker container, you will end up with an empty database. To fix this, update GreedyBear to version 3.0.1 or later, and your historic data will be visible again. For further information, please refer to this [issue](https://github.com/GreedyBear-Project/GreedyBear/issues/766).

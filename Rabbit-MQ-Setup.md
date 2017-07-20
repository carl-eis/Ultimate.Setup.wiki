RabbitMQ - Quickstart Guide
==============

## Get RabbitMQ via Direct Download

    $ wget https://github.com/rabbitmq/rabbitmq-server/releases/download/rabbitmq_v3_6_10/rabbitmq-server_3.6.10-1_all.deb
    $ sudo dpkg -i rabbitmq-server_3.6.10-1_all.deb
    $ sudo apt-get install -f 

The server should start using defaults. You can [customise the RabbitMQ environment](https://www.rabbitmq.com/configure.html#customise-general-unix-environment). Also see how to [configure components](https://www.rabbitmq.com/configure.html#configuration-file).

## Start the RabbitMQ Service

    $ service rabbitmq-server start


> Note: The server is set up to run as system user  rabbitmq. If you change the location of the node database or the logs, you must ensure the files are owned by this user (and also update the environment variables).

## Default user access

The broker creates a user guest with password  guest. Unconfigured clients will in general use these credentials. By default, these credentials can only be used when connecting to the broker as localhost so you will need to take action before connecting from any other machine.

See the documentation on [access control](https://www.rabbitmq.com/access-control.html) for information on how to create more users, delete the guest user, or allow remote access to the guest user.

## Finally...

More detailed instructions [can be found here](https://www.rabbitmq.com/install-debian.html).
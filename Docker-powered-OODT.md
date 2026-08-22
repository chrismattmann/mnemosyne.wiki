# Docker powered OODT

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Docker+powered+OODT](https://cwiki.apache.org/confluence/display/OODT/Docker+powered+OODT)
> Confluence page id: `50857496`; version: `4`; updated: `2019-03-27T04:18:43.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

# Running

Docker containers are an emerging technology that allows users to run ultra lightweight virtual machines on their computer.

If you have Docker installed you can use the latest OODT RADiX release using docker by running:



    docker pull buggtb/oodt

    docker run -p 8080:8080 -p 9000:9000 -p 9001:9001 -p 9002:9002 -p 2001:2001 -p 9200:9200  --name my_first_oodt -i -t oodt



The -p command forwards ports to localhost. So you can use all the components with a single command. User can login to OPS UI by visiting <http://localhost:8080/opsui>

If you want to access to the services individually on the system, you will have to forward relevant ports appropriately or directly use above command.to

If you want to build a customized OODT Docker container, please refer [this](https://medium.com/devopslinks/apache-oodt-with-docker-84d32525c798) medium article.

# Future

Docker offers very powerful networking and distribution capabilities so in the future we will be building out this service to allow a highly scalable yet quick to deploy OODT setup.

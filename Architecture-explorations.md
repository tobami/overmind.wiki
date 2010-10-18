We are exploring the possibility of integrating Vogeler in a configuration management role, and eyes as the monitoring system.

* Vogeler [[diagram|http://github.com/lusis/vogeler/raw/gh-pages/vogeler.jpg]]
* Eyes [[diagram|http://bytebucket.org/heckj/eyes/wiki/architecture.png]]

Overmind will need a work queue, among other things to be able to launch nodes in a massively parallel way, as well as to sync with providers in the background. The most probable technology will be [[Celery|http://celeryproject.org/]], on top of [[RabbitMQ|http://www.rabbitmq.com/]]

By reusing the RabbitMQ for both CMS and monitoring, a system can be achieved with a minimum of moving parts and thus complexity:
[[/images/overmind_fusion.png]]
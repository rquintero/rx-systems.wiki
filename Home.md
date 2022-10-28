# Kafka

kafka-topics.sh --bootstrap-server=localhost:9092 --list

kafka-topics.sh --bootstrap-server=localhost:9092 --describe --topic rpp-movement-wall-topic

kafka-console-producer.sh --bootstrap-server=localhost:9092 --topic rpp-movement-wall-topic

kafka-console-consumer.sh --from-beginning --bootstrap-server=localhost:9092 --topic rpp-movement-wall-topic



# RabbitMQ

docker run --rm -it --hostname my-rabbit -p 15672:15672 -p 5672:5672 rabbitmq:3-management

# Git - GitHub

git remote show origin

git remote set-url origin git@github.gapinc.com:riquint/rtsApp.git

git remote rm origin

git log --pretty=oneline

git log -p -2



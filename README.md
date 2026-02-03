# EMQX MQTT Broker Deployment

Deployed EMQX on AWS EC2 using Docker.

Features:
- MQTT broker (EMQX)
- Authentication (bcrypt)
- ACL authorization
- Webhook integration
- Prometheus monitoring

Run:
docker-compose -f docker-compose.mqtt.yml up -d

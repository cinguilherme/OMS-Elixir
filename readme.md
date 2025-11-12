## OMS 

### Order Management System (OMS) Team: Builds and maintains the system that powers our world-class logistics network. Through advanced automation, intelligent routing, and robust order management tools, this team enables leading omni-channel brands to achieve significant optimizations and cost savings.

### This repository houses the code for the OMS team. Is a Elixir based web system that handles the entire order lifecycle, from order creation to delivery.

### The system is designed to be highly scalable and efficient, and is built to handle the large volumes of orders that we process.

### The system is built using the following technologies:

- Elixir
- Phoenix
- PostgreSQL
- Redis
- Kafka
- RabbitMQ

The API handles the following resources:

- Orders v1
- Customers - not implemented yet
- Products - not implemented yet
- Inventory - not implemented yet
- Shipping - not implemented yet

Every resource state change is an event that is published to Kafka.

The DB that houses the live state is a PostgresSQL database.

The Redis is a caching layer for the API.

The outside world interacts with the API through a RESTful API and consuming its events.

The API is also a consumer of events from other systems, such as automatic order creation based on some other events it will consume from kafka and automatic inventory updates based on internal and external events such as Orders and Shipments internally or from other systems such as a WMS or ERP system.

There is also a WEB UI that will consume this API and provide a user interface for the users to manage their orders and inventory, but its not part of this repository and its API is not designed to be used by the WEB UI alone.

# Module 9 Tutorial B - Visualizing and Architectural Risk

## 1. The Current Architecture of the Group

The current architecture of the JSON project consists of several main subsystems, including Inventory & Catalog, Order, Wallet, Authentication & Profile, and Voucher & Promo. These subsystems are used by three main actors: Jastiper, Titiper, and Admin. In the original architecture, several services communicate directly with each other and also depend on database access for storing and retrieving application data. For example, the order system needs to interact with inventory for stock reservation, wallet for balance deduction, voucher and promo for discounts, and authentication and profile for user access. This architecture can work for the current project, but it also creates tight coupling between services because several business processes depend on direct communication. If one service becomes slow or unavailable, the related business flow can also be affected.

### Original Architecture - C4 Context Diagram

![Original Architecture C4 Context Diagram](docs/original-context.png)

## 2. The Future Architecture of the Group

The future architecture modifies the current design by introducing an API Gateway, JWT Validator, Message Broker, and event-driven communication between services. Instead of making all services depend on direct synchronous calls, several important business flows are handled through events. For example, when an order is created, the Order Service can publish an `OrderCreated` event to the Message Broker. Other services such as Inventory Service, Wallet Service, and Voucher Service can then consume the event based on their own responsibility. This reduces direct dependency between services and makes the system more flexible. The modified architecture also supports better scalability because each service can be scaled independently based on its workload.

### Modified Architecture - C4 Context Diagram

![Modified Architecture C4 Context Diagram](docs/modified-context.png)

### Event-Driven Architecture

The event-driven architecture is applied so that services do not always need to call each other directly. The Message Broker works as the middle layer that receives events from one service and distributes them to the services that need those events. This is useful for processes such as order creation, stock reservation, wallet deduction, and voucher validation. By using events, the system becomes more responsive because the publisher can continue its work after sending an event. The consumer services can process the event asynchronously based on their own capacity. This also helps reduce the risk of one slow service blocking the whole transaction flow.

![Event-Driven Architecture](docs/event-driven.png)

## 3. Explanation of Risk Storming of the Group

Risk storming is applied because the original architecture has several possible risks, especially in service dependency, data consistency, and transaction reliability. In the current architecture, order processing depends on several other services such as wallet, inventory, and voucher. If one of these services fails during a transaction, the system may end up with inconsistent data, such as stock being reserved but wallet balance not being deducted. Another risk is that direct service-to-service communication can make the system harder to maintain when the number of services grows. The modified architecture reduces these risks by using a Message Broker and applying the Saga Pattern. With Saga, each service can handle its own local transaction and publish the next event, while failed steps can be handled using compensation logic. This makes the system more reliable because the whole business process does not depend on one large centralized transaction.

### Saga Pattern Implementation

The Saga Pattern is used to manage distributed transactions across multiple services. For example, when an order is created, the system may need to reserve inventory, deduct wallet balance, and apply voucher or promo data. Each of these steps belongs to a different service, so using one direct transaction across all services would be difficult. By using Saga with event-driven communication, every service can process its part and then publish the result. If one step fails, the system can run a compensating action, such as cancelling the order or releasing reserved stock. This approach helps the architecture handle failure more safely.

![Saga Pattern](docs/saga-pattern.png)

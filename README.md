# Module 9 Tutorial B - Visualizing and Architectural Risk

## 1. The Current Architecture of the Group

The current architecture of the JSON project consists of several main subsystems, including Inventory & Catalog, Order, Wallet, Authentication & Profile, and Voucher & Promo. These subsystems are used by three main actors: Jastiper, Titiper, and Admin. In the original architecture, several services communicate directly with each other and also depend on database access for storing and retrieving application data. For example, the order system needs to interact with inventory for stock reservation, wallet for balance deduction, voucher and promo for discounts, and authentication and profile for user access. This architecture can work for the current project, but it also creates tight coupling between services because several business processes depend on direct communication. If one service becomes slow or unavailable, the related business flow can also be affected.

### Original Architecture - C4 Context Diagram

![Original Architecture C4 Context Diagram](docs/original-context.png)

# 1. Business Middle Platform
## 1.1 Background
In the dynamic landscape of business operations, the need for a unified middle platform has become increasingly apparent. Traditional organizational structures often result in each department developing similar systems, leading to a waste of resources and a lack of cohesive functionality. A business middle platform, however, offers a comprehensive solution that streamlines processes, enhances efficiency, and ensures scalability.
* **Unified platform**
 > One of the primary benefits of a middle platform is the consolidation of similar features across different departments. Instead of each unit developing its own system for handling orders, goods, or payments, a unified platform can handle these features efficiently. This not only saves resources but also facilitates future evolution. As the business grows and new requirements emerge, the middle platform can be easily adapted to accommodate these changes, ensuring that the organization remains agile and competitive.
* **The formalization of architecture**
> The formalization of architecture is another key advantage of a middle platform. It eliminates the chaos of disjointed call chains and unclear request chains, replacing them with a structured and organized flow of information. This clarity not only improves communication within the organization but also enhances system reliability and reduces the potential for errors. By centralizing key processes, the middle platform ensures accuracy and consistency, thereby improving overall operational efficiency.

* **Data perspective**
> From a data perspective, a middle platform offers significant advantages. It acts as a central repository for all data, ensuring that information is readily accessible and easily shared across different departments. This not only facilitates better decision-making but also enables advanced analytics and data-driven insights. By providing a unified view of business operations, the middle platform empowers organizations to make informed decisions, optimize processes, and drive innovation.

* In conclusion, the business middle platform represents a transformative approach to streamlining operations, enhancing efficiency, and ensuring scalability. By consolidating similar features, formalizing architecture, and centralizing data, it offers a unified solution that addresses the challenges faced by traditional organizational structures. By embracing this platform, businesses can achieve a competitive edge, drive innovation, and pave the way for future growth.

## 1.2 Best practice
* > **Business Architecture Diagram**
![Architecture](https://github.com/williamwen2/design_doc/blob/main/ar.jpeg)

![ss](https://github.com/williamwen2/design_doc/blob/main/System%20Interaction.drawio.png)

# 2.Service orchestration
## 2.1 Background
Service orchestration is a crucial aspect of modern software development, allowing organizations to build complex applications with ease. Here are three key points that highlight the importance of service orchestration:

## 2.2 Key points:
* > _**Capabilities are reusable**_: Service orchestration enables developers to create reusable components, or capabilities, which can be leveraged across different applications. This not only saves time and effort but also ensures consistency across the organization.

* > _**Optimized Resource Utilization:**_
Orchestration tools can optimize the use of resources by scheduling services efficiently. This can lead to cost savings by reducing the need for additional hardware or cloud resources.
Through service orchestration, we can build multiple flows with low cost: By utilizing pre-built capabilities, developers can quickly assemble multiple flows to meet various business needs. This reduces the need for custom coding, thereby lowering the overall cost of development.

* > _**Simplify process**_ of a sort of complex business flow: Service orchestration streamlines the process of creating complex business flows. By breaking down the process into smaller, manageable tasks, developers can easily understand and modify the flow, making it more efficient and maintainable.

* > _**Modularity and Scalability:**_
By orchestrating services, developers can create modular applications that are easier to scale. As business needs grow, additional services can be added without significant rework, thanks to the decoupled nature of service orchestration.

* > _**Improved Agility**_
: Organizations that adopt service orchestration can respond faster to market changes. New services can be integrated seamlessly, and existing services can be updated independently, allowing for continuous improvement and innovation.

* > _**Enhanced Collaboration**_
: Service orchestration fosters a collaborative environment where different teams can work on specific services without interfering with each other's work. This leads to better communication and a more cohesive development process.

* > _**Robust Error Handling:**_
Orchestration platforms often come with robust error handling mechanisms, ensuring that if one service fails, the entire process can be gracefully recovered or an alternative path can be taken to achieve the desired outcome.

* > _**Compliance and Security:**_
Service orchestration can help organizations adhere to regulatory requirements more easily. By defining and enforcing policies at the orchestration level, sensitive data can be protected and compliance checks can be automated.

* > _**Visibility and Monitoring**_
With service orchestration, it's easier to track the flow of data and transactions through an application. This transparency improves debugging and monitoring, allowing for quicker resolution of issues.


# 3.Best practices(In distributed Systems)
## 3.0 How to handle high traffic
## 3.1 DB sharding
## 3.2 Load balance strategy
In the realm of distributed systems, load balancing is a critical component that ensures the efficient distribution of incoming requests across multiple servers. By effectively distributing the load, load balancing strategies contribute to system scalability, high availability, and reduced response times. This essay will analyze various load balancing strategies employed in distributed systems, highlighting their advantages and limitations.
* Round Robin
* > Strategy: In the round-robin approach, incoming requests are distributed sequentially among available servers. For example, if there are three servers, the first request goes to Server A, the second to Server B, and the third to Server C. The sequence then repeats.
* > Advantages: Simple to implement, provides equal load distribution over time.
* > Limitations: Can lead to imbalanced loads in the short term, as it does not consider server loads or response times.

***

* Least Connections
* > Strategy: This strategy directs requests to the server with the fewest active connections. It aims to distribute the load based on the current load of each server.
* > Advantages: Avoids overloading busy servers, provides a more even distribution in real-time.
* > Limitations: Can be less predictable and may lead to underutilization of some servers.

***

*  IP Hash:

* > Strategy: IP hash distributes requests based on the client's IP address. A consistent mapping is created between the client's IP and a specific server, ensuring that requests from the same client always go to the same server.
* > Advantages: Maintains session states, useful for applications that require sticky sessions (e.g., websocket connections, chatbot, customer service).
* > Limitations: Can be less flexible in terms of load distribution and does not scale well with a large number of clients.

***

* Response Time-Based:
* > Strategy: This strategy measures the response time of each server and directs requests to the server with the shortest response time. It aims to balance the load based on the current performance of each server.
* > Advantages: Promotes high performance by routing requests to the fastest server.
* > Limitations: Requires additional monitoring and can be complex to implement.

***

* Weighted Methods:

* > Strategy: In this approach, each server is assigned a weight based on its capacity or performance. Requests are distributed based on these weights, allowing for more powerful servers to handle a larger share of the load.
* > Advantages: Allows for heterogeneous server environments, provides flexibility in load distribution.
* > Limitations: Can be complex to manage and may require regular updates to server weights.

***

* _Destination Hashing:_
* > Strategy: Similar to IP hashing, but instead of using IP addresses, it uses destination-specific hashing. This involves hashing the destination of the request (e.g., the database or service being accessed) and using the hash to select a server.
* > Advantages: Maintains session states and can be used for load balancing across different types of services.
* > Limitations: Requires careful management of hashing functions and can be less flexible.

## 3.3 Distribed Message 
## 3.4 Distributed Transaction
### 3.4.1 TCC(advanced version)
### 3.4.2 Sagas
### 3.4.3 Message
### 3.4.4 2PC(XA)
### 3.4.5 3PC(XA)

# 4.Performance Tuning
## 4.1 DB related
### 4.1.1 Index 


# 5. AWS Sulotion

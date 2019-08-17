### What is a Microservice? 
* Microservices are a architectural style. 
* A microservices architecture consists of a collection of small, autonomous services. Each service is self-contained and should implement a single business capability

### Advantages?
* Resilient
* Highly Scalable
* Independently deployable
* Evolve quickly

### Advantages?
* **Agility** -easier to mange bug fixes, no need to rebuild and redeploy the entire app, quickly and easily rollback a release in case of an issue.
* **Small code, small team** - easily Manageable by a small team. Code base is easily understandable(as it is small). Adding new feature is very easy as the dependency is minimal
* **Mix of technologies** - team can pick their own language, tool, framework
* **Resiliency** - if a microservice is unavailable, it wont affect the entire app. It should self heal quickly.
* **Data isolation** - much easier to perform schema update as the data is independent

### Characteristics
* services are small, independent, and loosely coupled
* small enough that a single small team of developers can write and maintain it
* Services can be deployed independently. A team can update an existing service without rebuilding and redeploying the entire application
* Services are responsible for persisting their own data or external state. This differs from the traditional model, where a separate data layer handles data persistence.
* Services communicate with each other by using well-defined APIs. Internal implementation details of each service are hidden from other services.
* Services don't need to share the same technology stack, libraries, or frameworks.

### When should you build  microservices?
* Large applications that require a high release velocity
* Complex applications that need to be highly scalable
* Applications with rich domains or many subdomains
* An organization that consists of small development teams

### Challenges
 * **Complexity** - a micro service has more components. each system is simple but the entire system is more complex

* **Development and Testing** - when there are service dependencies, developing and refactoring across service boundary is complex

* **Lack of governance** - too many tools, teams, technologies may lead to problem

* **Network congestion and latency** - because of more service interconnection, there will be more congestion and latency







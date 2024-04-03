Welcome to the Cloud-design-patterns wiki!
https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside
- for building reliable, scalable, secure applications  

# Challenges in cloud development
 - 1. Data management patterns
     - Data is typically hosted in different locations and across multiple servers for reasons such as performance, scalability or availability
     - data consistency need to be maintained
     - 1. Cache-Aside	Load data on demand into a cache from a data store
     - 2. CQRS	Segregate operations that read data from operations that update data by using separate interfaces.
     - 3. Event Sourcing	Use an append-only store to record the full series of events that describe actions taken on data in a domain.
     - 4. Index Table	Create indexes over the fields in data stores that are frequently referenced by queries.
     - 5. Materialized View	Generate prepopulated views over the data in one or more data stores when the data isn't ideally formatted for required query operations.
     - 6. Sharding	Divide a data store into a set of horizontal partitions or shards.
     - 7. Static Content Hosting	Deploy static content to a cloud-based storage service that can deliver them directly to the client.
     - 8. Valet Key	Use a token or key that provides clients with restricted direct access to a specific resource or service.

 - 2. Design and implementation patterns
 - 3. Messaging patterns





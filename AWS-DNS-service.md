# Amazon Route 53
Amazon Route 53 是一种可用性高、可扩展性强的云域名系统 (DNS) Web 服务。
Amazon Route 53 高效地将用户请求连接到 AWS 中运行的基础设施，例如 Amazon EC2 实例、Elastic Load Balancing 负载均衡器或 Amazon S3 存储桶，还可以将用户路由到 AWS 外部的基础设施。您可以使用 Amazon Route 53 配置 DNS 运行状况检查以将流量路由到正常的终端节点，或者独立监控应用程序及其终端节点的运行状况。Amazon Route 53 Traffic Flow 让您可以通过多种路由类型（包括基于延迟的路由、Geo DNS 和加权轮询）轻松管理全球流量，所有的路由类型都可以与 DNS 故障转移进行组合，以实现各种低延迟容错架构。
# Amazon Route 53 特色
## Geo DNS
根据终端用户的地理位置，将其路由到您指定的特定终端节点。

Route 53's Geo DNS support lets you balance load by directing requests to specific endpoints based on the geographic location from which the request originates. Geo DNS makes it possible to customize localized content, such as presenting detail pages in the right language or restricting distribution of content to only the markets you have licensed. Geo DNS also lets you balance load across endpoints in a predictable, easy-to-manage way, ensuring that each end-user location is consistently routed to the same endpoint. Geo DNS provides three levels of geographic granularity: continent, country, and state, and Geo DNS also provides a global record which is served in cases where an end user's location doesn't match any of the specific Geo DNS records you have created. 
## 运行状况检查和监控
Amazon Route 53 可以监控应用程序的运行状况和性能，还能监控 Web 服务器和其他资源。
## DNS 故障转移
自动将您的网站访客路由到其他位置以避开故障站点。
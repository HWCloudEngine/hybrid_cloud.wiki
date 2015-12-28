>**More** and more enterprise are thinking about how to leverage the usage of private cloud and public cloud. Public cloud have very good scalability and have cost advantage in many cases, and Private cloud have more security assurance and have more feasibility for IT administrator. It is a hard decision to choose just one of them.
A traditional Cloud Broker can provider a basic multi-cloud management function, but it is not a good experience for the administrator, since they still feels like they are using multiple separated clouds with a unified UI style. What's worse is that they need to learn one more type of operational mode and API besides the existing clouds APIs.

>A hybrid cloud solution is required. It should provide smooth inter-cloud management which makes you feels just like managing one cloud, and it should provide a existing standard API and operational mode which makes you shorten learning curve and easy to integrate with industry existing services.

>This Hybrid Cloud Project is targeting to find such a solution.

# Hybrid Cloud Typical Use Case
A typical web application is composed with 3 different tiers, the load balancer tier, the web front tier, and the app backend tier. To maximum the bandwidth usages(Public cloud alway have much more internet bandwidth than private cloud), and also keep security sensitive part under control. Deploy non-critical Application (Web Front) in multiple suitable Public cloud and deploy critical application(APP backend) in private cloud is an good practice. Most End-user data flow will be terminated in web front after they access most static web pages, and very few data will come to APP backend. This will obviously improve end-user experience. ![Cross Cloud Deployment Use Case](https://help.github.com/assets/images/site/fork-a-repo.gif)

Auto Scaling the application into Public Cloud to solve  the “Cloud Burst” challenge & enable Dev&Test in public Cloud instead of private cloud.  
Easy migrating between Private Cloud and Public Cloud without changing any configuration, which give end-user the freedom to choose suitable cloud in different life cycle.








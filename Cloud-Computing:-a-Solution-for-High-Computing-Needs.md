# Introduction
Cloud computing took the world by surprise by enabling businesses’ access to computing power, storage, and databases. This is incredible as it is a cost-effective and agile alternative to the previous solution. Many years ago, businesses who needed servers had to consult firms to build physical servers on site that required high upfront costs and specialized staff that created maintenance burdens and problems with limited scalability. Each of them have entire buildings filled with computers whose entire job serves to perform work for its clients.  For the purposes of this capstone, cloud computing has various providers, and various applications for raspberry pis, such as remote use, data storage, and big data analytics.

# How does cloud computing work?
At a high level, cloud computing is a distributed system created with data centers and servers built by companies, such as Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). These servers enable virtualization for the next generation of computing: internet of things, which is when there are so many sensors and data that a singular computer is no longer able to keep up, so a system of small computers processing a handful of sensors is required. 

There are various types of cloud computing that differ between how much abstraction there is, such as Function as a Service (FaaS), Software as a Service (SaaS), and Infrastructure as a Service (Iaas). This does not include all the types of services, but this list are examples of cloud from high levels to low levels of abstraction. FaaS is a high level architecture, in which clients call specific functions. The user does not need to manage the server running these calls at all, and it is all managed by the cloud providers. On the other hand, for IaaS, the client needs to manage even the low-level details, like the physical computing resources, data storage, security, etc. 

All of these services work by sending requests to these servers across the network as seen in the image below. The cloud providers manage these requests and delegate the tasks to an appropriate amount of resources across their data centers depending on the distance to the nearest data center, the traffic, and the computing needs. 

![Cloud Computing Architecture](https://images.spiceworks.com/wp-content/uploads/2021/07/09134159/38-3-e1715636964776.png)
# Amazon Web Services
AWS has Amazon EC2 and AWS Lambda. Amazon EC2 is a scalable virtual private cloud. It has various instance types for specific workloads, like general-purpose, compute optimized, memory optimized, accelerated computing, storage optimized, and high performance computing instances. All these types and options can be found [here](https://aws.amazon.com/ec2/instance-types/) comparing the number of virtual CPUs, memory, storage, and bandwidth. 

On the other hand, AWS Lambda is serverless computing, which offers many advantages. Serverless computing is computing power without the need for a whole virtual computer. It's an architecture that provides backend services on an as-used basis, which allows users to write and deploy code without worrying about the infrastructure. Lambdas can be used for video and voice command processing by capturing the data locally then sending it to the cloud for processing.

For integration with the raspberry pi, Amazon has a great tutorial found [here](https://docs.aws.amazon.com/iot/latest/developerguide/connecting-to-existing-device.html). It describes how to install the required tools and libraries to the raspberry pi as well as how to install and run a sample application and view the results.
# Microsoft Azure
Azure offers a secure cloud platform that manages infrastructure data, analytics, and AI solutions with the latest industry-leading AI services. Like AWS, Azure also has various options depending on the client needs that can be found [here](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/series/#resources). The official tutorial from Microsoft for integration with the raspberry pi can be found [here](https://learn.microsoft.com/en-us/azure/iot-hub/raspberry-pi-get-started). 
# Google Cloud Platform
Google’s cloud service offers similar services as Azure for secure computing with integration from their own AI, called Gemini, that serves to aid with building AI agents and code generation, similar to GitHub Copilot. While GCP is very similar to the other cloud services, Google is offering a $300 credit upon signup to users, which may be of interest to students who want to reduce costs for the course. Pricing information can be found [here](https://cloud.google.com/). As for integration with the raspberry pi, there are various tutorials available:
* ["Cloud IoT step-by-step: Connecting Raspberry PI + Python"](https://medium.com/google-cloud/cloud-iot-step-by-step-connecting-raspberry-pi-python-2f27a2893ab5)
This provides a general step-by-step tutorial.
* ["Rapid Hardware Prototyping: Connect Your Raspberry Pi to Google Cloud IoT"](https://lembergsolutions.com/blog/rapid-hardware-prototyping-connect-your-raspberry-pi-google-cloud-iot)
In addition to a step-by-step tutorial, it offers additional Internet of Things case studies of what the author has done with raspberry pi and cloud computing.
* ![Cloud Computing Architecture](https://images.spiceworks.com/wp-content/uploads/2021/07/09134159/38-3-e1715636964776.png)[“Use Google Cloud Vision On the Raspberry Pi and GoPiGo"](https://www.dexterindustries.com/howto/use-google-cloud-vision-on-the-raspberry-pi/)
This provides a tutorial with an emphasis on Google’s Cloud Vision API.







References
* [Connect a Raspberry Pi or other device - AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/connecting-to-existing-device.html)
* [What is serverless computing? | Serverless definition](https://www.cloudflare.com/learning/serverless/what-is-serverless/)
* [Why use serverless computing? | Pros and cons of serverless](https://www.cloudflare.com/learning/serverless/why-use-serverless/#:~:text=Serverless%20computing%20offers%20a%20number%20of%20advantages%20over%20traditional%20cloud,all%20at%20a%20reduced%20cost.)
* [Serverless Computing - AWS Lambda](https://aws.amazon.com/pm/lambda/?trk=e0e0d4be-47fe-4336-ab69-7eece7f3d36e&sc_channel=ps&ef_id=Cj0KCQiAire5BhCNARIsAM53K1hKwpySf_-B29_fFoJDIQFPxvSUgEF0MkfElmsJ6IhJtzewyetYfmIaAuVOEALw_wcB:G:s&s_kwcid=AL!4422!3!652240143523!e!!g!!amazon%20lambda!19878797032!147151597893&gbraid=0AAAAADjHtp-UMFqBQyp3CVmvxYULaW_HX&gclid=Cj0KCQiAire5BhCNARIsAM53K1hKwpySf_-B29_fFoJDIQFPxvSUgEF0MkfElmsJ6IhJtzewyetYfmIaAuVOEALw_wcB)
* [Amazon EC2 Instance types](https://aws.amazon.com/ec2/instance-types/)
* [Comparing AWS, Azure, GCP](https://www.digitalocean.com/resources/articles/comparing-aws-azure-gcp#)
* [What is Cloud Computing](https://aws.amazon.com/what-is-cloud-computing/)
* [Virtual Machine series](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/series/#resources)
* [Connect Raspberry Pi to Azure IoT Hub](https://learn.microsoft.com/en-us/azure/iot-hub/raspberry-pi-get-started)
* [Build Applications with Azure](https://azure.microsoft.com/en-us/resources/developers/)
* [Cloud Computing](https://en.wikipedia.org/wiki/Cloud_computing#:~:text=The%20main%20enabling%20technology%20for,managed%20to%20perform%20computing%20tasks.)
## Welcome to the image-service wiki!
Dragonfly image-service (Nydus) is a container image acceleration tool. It is written in rust. It was developed at Alibaba Cloud and Ant Group. 
The project designs and implements user space filesystem on top of a container image format that improves over the current OCI image specification.

## Features
* Container images are downloaded on demand
* Chunk level data duplication
* Flatten image metadata and data to remove all intermediate layers
* Only usable image data is saved when building a container image
* Only usable image data is downloaded when running a container
* End-to-end image data integrity
* Compactible with the OCI artifacts spec and distribution spec
* Integrated with existing CNCF project dragonfly to support image distribution in large clusters
* Different container image storage backends are supported

## Understanding Dragonfly image-service (Nydus)
* Our talk on Open Infra Summit 2020: [Toward Next Generation Container Image](https://drive.google.com/file/d/1LRfLUkNxShxxWU7SKjc_50U0N9ZnGIdV/view)

## Getting Started
(WIP)

## Contributing to Nydus
You are welcome to send pull requests to contribute to Nydus code base! Check [Nydus-Contribution-Guide] (WIP) for guideline.
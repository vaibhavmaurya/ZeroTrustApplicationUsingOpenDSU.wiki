# Table of Contents
- [Introduction](#introduction)
- [Self Sovereign Client Application](#self-sovereign-client-application)
- [Service Market Place](#service-market-place)
- [User Subscription to Published Applications](#user-subscription-to-published-applications)
    - [Subscribed Application Resolution](#subscribed-application-resolution)


## Introduction

As we already know, if we want to be socially active, we need to make an account with social media platforms. The account which actually encapsulates our contact details together with our social behavior is stored in social media platform. And we must accept the fact that this data will be shared without our consent, though now the platforms asks before sharing, but who knows.

Currently, there is a huge effort to build a platform where user will own the data and the process, which happens with the data on behalf of the user. One of the concept is [Self Sovereign Application](https://www.sciencedirect.com/science/article/pii/S1877050920320640), which is based on the [Self Sovereign Identity](https://en.wikipedia.org/wiki/Self-sovereign_identity).

Here I am going to discuss following major issues in the security. Together with these issues I am giving certain keywords/tags/hashtags, which may give a quick idea about the expected solution.

- Data Ownership [#DID](https://www.w3.org/TR/did-core/), [#Self Sovereign Identity](https://en.wikipedia.org/wiki/Self-sovereign_identity)
- Data Integrity and consistency #Blockchain #Versions in blockchain
- Business Process or simply a process integrity #Smart Contracts
- Web Application Ownership [#Self Sovereign Application](https://www.sciencedirect.com/science/article/pii/S1877050920320640)

Let's start with the user/client side of the large solution.

## Self Sovereign Client Application

![SSApp](https://github.com/vaibhavmaurya/ZeroTrustApplicationUsingOpenDSU/blob/main/doc/images/Client%20Application-SSApp.drawio.png)

Self Sovereign Client Application has two major components.

#### Web Application Launchpad
Launchpad can be based on any framework, which supports MVC design pattern. Application pages can be loaded based on the Frontend Router. The Frontend Router contains the application location in the server. Though as per the [SSApp Architecture in OpenDSU](https://opendsu.com/openDSU/rfc028), usage of Webcardinal is recommended but in my opinion the Launchpad as a concept should agree with the current frontend frameworks and the best practices.

The web artefacts in the [SSApp architecture](https://opendsu.com/openDSU/rfc028) are stored in the remote location as DSU. Here I would like to take another idea, since in a true MVC design pattern, it would be enough to use DSU for the Model only.

#### DSU Agent
The DSU agent encapsulates the [Resolver](https://opendsu.com/openDSU/rfc028). Resolver uses [KeySSI](https://opendsu.com/keyssi/rfc002) to create [DSU Object](https://opendsu.com/sdk-basics/rfc063), which is further used to store and anchor the data. DSU Agent is recommended to run on local and personal devices.
[OpenDSU SSApp](https://opendsu.com/openDSU/rfc028) currently can run in a JavaScript VMs, though I am still exploring this part. DSU agent can be any one of the below.
1. Any Nodejs server running locally inside the [Electronjs (Desktop/Mobile application framework)](https://www.electronjs.org)
2. Running in the browser as extension together with the static page.
_Exploring more options._

There is a better way to run an agent in the browser is WASM or WASI, so may be in future I'll rewrite the resolver in Go, which can easily be embedded in the browser and can support any web framework.

The DSU agent also encapsulates the Service Router. Any application loaded in the Application Launchpad have their own set of service logic and calls. The Service Router routes the request and response as per the individual application. 

_**TODO**_


[ ] Explore WASM and WASI Nodejs
 



   


## Service Market Place


## User Subscription to Published Applications

### Subscribed Application Resolution

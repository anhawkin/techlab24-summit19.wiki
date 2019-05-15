Welcome to Techlab24 at Adobe Summit 2019!

It's good to have you here and we hope this resource will prove useful today and in the future as a reference. We're going to cover a lot in the next 45 minutes. 

We've designed a lab that places some Adobe Experience Cloud technology in the context of potential use cases. We heard feedback from previous labs that it's useful to go through the theoretical process of configuring and connecting to services and sending and receiving data but it's even more useful to see it practically applied.

In a change to the usual lab format we will be having a mix of answering questions and coding. Don't worry, this lab will definitely be technical and the questions will require you to review and run code. And please don't forget to provide your feedback on this lab so we can improve - it really is valuable!

## Target Server Side Delivery
The first thing we're going to look at is the server side delivery from Adobe Target. Now, we've covered this in previous labs but more from a conceptual level with only basic practical use cases. Let's take a look at how we can integrate this API into a Node.js application. 

If you take a look at app.js and [this](https://www.npmjs.com/package/@adobe/target-node-client) resource you'll find everything you need to answer the questions in [round one](https://anhawkin.businesscatalyst.com/summit/techlab24-quiz.html).   

## Batch API
By default the Node package utilises the [batch API](http://developers.adobetarget.com/api/#server-side-batch-delivery). This is very useful because we can reference multiple mbox parameters in a single request to the server and consume each response. In app.js this is exactly what we are doing. Simply referencing two different mboxes and handling the response accordingly. Now try [round two](https://anhawkin.businesscatalyst.com/summit/techlab24-quiz2.html).

## Runtime CLI

Let's explore the runtime CLI. Open the Terminal and check that wsk is present by simply running `wsk`. You should see a list of commands.

Adobe I/O Runtime is based on OpenWhisk, and uses its architecture to provide function-as-a-service.

The first thing we need to do is configure a `.wskprops` file. The OpenWhisk CLI uses a `.wskprops` file to configure the commands to work with a specific namespace: this means that at any given point in time, the wsk CLI will talk only with one namespace.

For integrations setup on the I/O console against your Experience Cloud Org ID this involves using `aio` commands. Details are available in the lab manual. For today, I have custom namespaces so you can simply use the local machines.

Details you need are:

`AUTH=<Your UUID>`
`APIHOST=runtime.adobe.io`
`NAMESPACE=<Your namespace>` 



### Quiz Links
[Round One](https://anhawkin.businesscatalyst.com/summit/techlab24-quiz.html)

[Round Two](https://anhawkin.businesscatalyst.com/summit/techlab24-quiz2.html)


### Useful Links
[Adobe Target Node Client](https://www.npmjs.com/package/@adobe/target-node-client)

[Adobe Target Server Side Delivery](http://developers.adobetarget.com/api/#server-side-delivery)



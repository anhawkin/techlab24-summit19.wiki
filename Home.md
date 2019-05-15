Welcome to Techlab24 at Adobe Summit 2019!

It's good to have you here and we hope this resource will prove useful today and in the future as a reference. We're going to cover a lot in the next 45 minutes. 

We've designed a lab that places some Adobe Experience Cloud technology in the context of potential use cases. We heard feedback from previous labs that it's useful to go through the theoretical process of configuring and connecting to services and sending and receiving data but it's even more useful to see it practically applied.

In a change to the usual lab format we will be having a mix of answering questions and coding. Don't worry, this lab will definitely be technical and the questions will require you to review and run code. And please don't forget to provide your feedback on this lab so we can improve - it really is valuable!

## The web application
The main website we will be working with is located [here](https://techlab24.azurewebsites.net/)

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

And run the following command from the terminal inside a new folder you create.

`wsk property set --apihost runtime.adobe.io --auth  <Your auth code from the Runtime team>  --namespace  <Your namespace from the Runtime team>`

Use the unique namespace and auth combination below that aligns with your terminal number. For example, if you are using terminal 1.

`wsk property set --apihost runtime.adobe.io --auth a36dfacc-c24a-4e76-adfa-ccc24ade76a1:qhxfbibRj6pUUZO6vWieBWoWTyDbXbZ4h6PO1opsVtw52GB13LzoJl0fDkbYialE --namespace anhawkin-summit-1`  

anhawkin-summit-1  
a36dfacc-c24a-4e76-adfa-ccc24ade76a1:qhxfbibRj6pUUZO6vWieBWoWTyDbXbZ4h6PO1opsVtw52GB13LzoJl0fDkbYialE

anhawkin-summit-2  
388dca43-1a36-4fa4-8dca-431a36bfa47e:Edg8Jvp4nRg6p4jmfizZxl3jAVgQTiFqvVLKDfoRmj2rnmbjtkGVWvxFAzaUUf8N

anhawkin-summit-3  
ba9fb34d-b6b4-45d8-9fb3-4db6b4e5d850:1oXzgpMmt1jUGhiT0otodDNEqMkJkCgRiCwv7sJSLWt0sQxnrFCzUlLrOwThuxae

anhawkin-summit-4  
30454150-cd40-481c-8541-50cd40c81c94:LHY8bP6VTSDkYQsD88tdHhf89k9fFIowtyoJF9itDNuvjmBlT3DSmMqSW7uB1Vd6

anhawkin-summit-5  
fc42a2f1-4b44-408a-82a2-f14b44d08a67:V6fneJ2iwDGdraElIEUbdIMUxKSCW6Kx54ikkajQonU6Z14NEQsV6oy8b4kq432p

anhawkin-summit-6  
70177fdf-938a-4e90-977f-df938a2e90cf:nD7IlahnVrUhMRcJvOCYMTKHvyBII4J2ZQtSWNRwdCWuw6uP3sgNqk8n588cKhww

anhawkin-summit-7  
f40d9f73-9182-4cf5-8d9f-7391827cf505:NF8UjlZxTr3FAZ36eZHAkoFKIKFW2RZ844JyBucVa6nLVnQiOQegotl7QPAh02IE

anhawkin-summit-8  
364ea5ff-ea31-4616-8ea5-ffea31d616fa:y1M2NV9GdGIdg1CinaWkSFUHKqVnhx59DyCYsTyvNNLJNYxjBMQmbuUx839qwOEs

anhawkin-summit-9  
757d6007-3366-4eb3-bd60-073366deb3c7:B10aaK8CvG5b6neLBx6LtDVvXjzdcPqnQ3r4cGc1lBucVOYjjtdRNwramyBHed8u

anhawkin-summit-10  
d716ded9-5539-4189-96de-d95539f1898d:gXBRpbPBhtCdInfLT3tun6u4Q3fIMKGlabvjwnx1S8zkEjI9D7x7SJgrxW0DAzOb

anhawkin-summit-11  
7e760895-5204-42af-b608-955204d2af30:froG0La2lzO3SklGkilY44aZcgxAIzJHIwcoWuldID5IaKCO2qQurMviEJ46KvGo

anhawkin-summit-12  
fe37b88c-3f9c-428f-b7b8-8c3f9c028fb0:IwIskb8ulUPsL9CM3GB0ZnSxyak362G6O3i102rwDna7n1Iann3UeMIrAfMEjpKp

anhawkin-summit-13  
3aed404a-f48c-428b-ad40-4af48c928b57:64d4L8YXQgL40305NikO9iatiZPksSJqALKYEPpAHttw4VBO3SqQ9XvkENYW1trn

anhawkin-summit-14  
fd8b984f-9632-4633-8b98-4f9632463359:2KRJ2ssrVGwLJwcSwtwdH7X2ZpKhqnust7mZD45XsghhLxNFyg3qmLbd1E57KBgs

anhawkin-summit-15  
f0f5d69e-56f8-406f-b5d6-9e56f8206fb1:em1kYRoRR7UPhcinQhKsM6t3U3atYmVaRXUn5RzUZ2INulbQcHZ3e1B5o3V5Ualc

anhawkin-summit-16  
5014658d-472a-4576-9465-8d472a8576d2:KMiUKhu3KKiDyGwvgb5oMuu5ADEmtuFQUThZ9DxmUIbwT0aNZppxcueiR4E3PGCS

anhawkin-summit-17  
86ea3342-6af3-4578-aa33-426af385782c:fOOYfJOQZNcQfGivUo0YuzkN7VaceQxYX9oM3sTFQktYmouXCimDKkKpKhFrNKDo

anhawkin-summit-18  
51c1ace6-6cfd-46b5-81ac-e66cfd56b537:MdebNbqyyqqOWpoXgyPVd54HGf4Og53vZS9eufCwDpDoGQWN7qGu1tSDO4jhQr40

anhawkin-summit-19  
bbf05642-82c7-4cc7-b056-4282c73cc7a0:VILFXWw9wnGpX5oAkyDSEjp04v4U1xYDlk5RETz6m7LEiqmH5LSBWwLy4BkLkfWU

anhawkin-summit-20  
829c6a28-da9e-4b20-9c6a-28da9e8b2039:Dr91JYD6gKpQXzBkYuLFtbpKlOGAjgBBdA93gIILgQnADbYoAOijgBuYSngjDsQQ

anhawkin-summit-21  
868b92be-37da-4e9a-8b92-be37da8e9a9c:35A3NMiMExJKRtlF6ltvFcBgK6TNo4yw8jMaJBmKN9VC5bU2O8EuhHhkg0JLWxxY

anhawkin-summit-22  
908ef71a-b424-45da-8ef7-1ab42475da76:xolcmJ7myM4cbQoSQXmTLC9jUJW89uvWZBgJwo0B360UzTU5voL9CVqwgsgJtn7v

anhawkin-summit-23  
10474dea-dc54-4074-874d-eadc54b0742b:X0Hrv6oKJPGNudH4QJMRLWq052vEThFhEQHZ2maik0mZTYQVAHPWhR1ybzyJQvpO

anhawkin-summit-24  
3d05a10f-85bc-4edd-85a1-0f85bccedd5e:5fM1w8oHbH77A0hayw6DwfmFkYJga7xF1qZtBHjoWdc5A9VjJWCAptmT6dOuMuzZ

anhawkin-summit-25  
ff7517f1-6d1c-47fe-b517-f16d1c37fead:9e6jt14LAob0SGqKAJnGRzG2teyBcaZMdfaBfqb0gLrqN0bdX1ESbQfMvVCqg3lh

anhawkin-summit-26  
7141ad80-6d24-4661-81ad-806d24b661eb:mcbiGdalxzGVDaeY5C8ju6y6kwMDsV7FAHiiYWwhDl4Mg1l14pcORIOQ8FEyw53f

anhawkin-summit-27  
15ceea5d-ab89-4666-8eea-5dab89766609:qgZRE4Bpv7Yetbcx17xjOz2M9sqNGqbVkaDCIjVvB5XVbDd2r1jJtkjpPqrVDWJb

anhawkin-summit-28  
e2fbb2b1-362c-4863-bbb2-b1362c086359:Tv7hg6xNqqFT08SZMt8sbIIVoCRggvRm2CWe16Aax8Ylo7IPRyDVWvwmsEDJVpWd

anhawkin-summit-29  
00e26d57-88ab-4bf0-a26d-5788abdbf07b:5Z7bDAxwHJDC3lWNWH6nO0Qq0sh7Q6JYE3l1s83M7kd9HGhriqp6YClcfti3nBko

anhawkin-summit-30  
db538c58-7386-43cf-938c-58738603cfbb:9jIKDWtwJe6SfLVzFUKEDhsJ2JthVY9hTKUuLu1lRvvr85vO5xjK1vTIFQSCUIQF

anhawkin-summit-31  
f16a4986-de35-4219-aa49-86de35e21990:g8vyf8KAfvUi2wmRwcGc1gHBSLYbZOpnQwCO1Yf6MyhWeYhYFMvb7X4fhNOUb7rL

anhawkin-summit-32  
7971fc47-0c10-4a06-b1fc-470c10aa0663:wwLkYH9Zd4dq2upDd7zaqFmX2zhLKOCtf7jsFWLrROu3o4hLiED1KmRHz1t1zdIH

anhawkin-summit-33  
76f7c588-bfb3-413e-b7c5-88bfb3613ee8:EYWYJnq82Xl8Xn3Am42aWm2NNQlx0Llokrc1aHjr34J3nG1GlbuMR0pz03t0qZVv

anhawkin-summit-34  
81039b4e-a56b-467f-839b-4ea56b567f91:tD8dhp9Gbse9hISgqQwEd7FcCoGKY2gxUZT52qJfKyJ78J2XDi2kKifdfEEAmIdm

anhawkin-summit-35  
97466b3a-5614-48bd-866b-3a5614d8bda6:KNigyN7p4OiMHbXUOCPfQwNe7ok1spg46KBd5yvVlLBpb3wPwzdmJSqfYZa03f5A

anhawkin-summit-36  
09120e11-d585-4021-920e-11d5851021d1:whbjPrUuDfvYbbMdr8XPJSBJ4Oqe3or2oA0LnvpDIDtyzcQnfi5PjehRBtcEdbk0

anhawkin-summit-37  
5531ece4-9891-4c44-b1ec-e498911c44b8:4LrWeJMP9bMiD1MeYp95kisTFimdhWnE9pa1FZ117g3mksI2rlxHvRJfCg5eS9XI

anhawkin-summit-38  
3c16e51b-3b91-46f8-96e5-1b3b9176f828:V2igvtEHKZHDH4XFjmcxplScBwyvjAGbZ4cqJD5MAHHNr3HGmRxsGGvR8YbZSyRz

anhawkin-summit-39  
7e3d1074-25f0-4893-bd10-7425f0c8931d:a20fKyTABPIh4cfZz9fOADx8k6JCs0XsAoJsxrfYTCVhYKtoSxhjhQ2ZoJPc45C8

anhawkin-summit-40  
d4dadd0e-ae2a-4b5d-9add-0eae2acb5df2:TSBZ5Et17yy2KIQ3gLixRiY21aR43hE7DMxPalzcS6tvIMYiijnvbaOJVmitaniK

anhawkin-summit-41  
25e5de2d-31d9-451e-a5de-2d31d9551e49:Y4pqrcu0KcnB8hBspdL4UdBnmFP3es9FHAnjILnr3LokHSlpioIkT0tK8g6RAjbw

anhawkin-summit-42  
22a6af71-ff9f-4b30-a6af-71ff9fbb3046:RipoZMYQE8Kxvz6sYwtBIamaa3jcOzV3BRcG63VaJdJOKiJSKa6o2YsDlADC59Ns

anhawkin-summit-43  
8ce7ae37-e813-45fd-a7ae-37e81305fda5:T9rPf4fyvVEGI2YY1pptEfGdBzX6VJdsbwaieaO8FeprAMps0Q8lXfP6CK61Z4jL

anhawkin-summit-44  
9d92d542-06ec-4ac2-92d5-4206ec9ac22a:5AofY59n20o8XxQv8ctf8ZoN9VEraTS7bX1l4d8U7Q8yqdH49J9vU8TiErxVpbyk

anhawkin-summit-45  
461c5032-4dd7-4d96-9c50-324dd78d968b:AnA4SXb5og7tK3OIYQyLpQS1R2kCezeyYujQeSszyp53UVcj7vEjfyOVTApUH1aM

anhawkin-summit-46  
13a35f39-9a79-4fa3-a35f-399a796fa3df:wpEV1lXczawuiceHQM5pKwNqyh4YI2enLBJOLRvBscZOKWcrYdRMLtP5cLctRVJC

anhawkin-summit-47  
0491100d-b3b8-47dd-9110-0db3b817dda4:3czGfq0yGYAJnXP9fDJtNPYY8eDmwCKNy6xQ6Q6Co4kvZBuNKZOeGzDmEqpzZFtT

anhawkin-summit-48  
36d0c2e8-0d0c-4f80-90c2-e80d0cff809f:eeMk0yZKsA8TFfiWYIBOgBbe94RiqWPJ7cZdW4fKTXQ9AAymQXUQlPBWrakFxx6V

anhawkin-summit-49  
b1fba8a3-37ad-41a8-bba8-a337ad21a8f9:KASg2ENTuj8kPf3flhXryrdg4k053KfY9v4YvzPHlbfqIhMycquSyJax5gnKIty7

anhawkin-summit-50  
095eaee6-c9b5-4e7a-9eae-e6c9b52e7afa:GnS7yv2iV8e7ziVhjFt1SxJ3ZRx8K22Cv6rYGdIfdHtn6T4KS4vrSIigKN6gljF0

anhawkin-summit-51  
8ca6843e-21fa-4304-a684-3e21fa830416:3axoyJ8Ik036S46h9tc2oNciudnZm08FUelQe66CiFrUIklc8ThDrpx7wplb76tx

anhawkin-summit-52  
2e99a77c-8437-4339-99a7-7c8437533924:kQTukovGRiQ3wK8g6frCnlluLjs7P1HyFYx8HU4oIbWf2u1xzLioI4WhsGaRiAoq

anhawkin-summit-53  
c65558f5-0922-4681-9558-f50922968109:xisZnov2oNjshqTSlpe5tSdVqngfxxqWilRZd4WTJewKQ84iztdNjuHkUUoQuder

anhawkin-summit-54  
6a83df75-ff83-4660-83df-75ff83166047:Zb2EFyQ6mVysDmk0f7cWHuQWE0s3YbY2xFrbTKpqo1AGJsvVfgKcFDoWMYAWqJI0

anhawkin-summit-55  
c7c8e969-b63a-4075-88e9-69b63a30754b:tAf3CG3n9LB5BUpQujer4ujYLVg4EbQi2R9dBUfv0uTplDs2Yxcbsmv6iJIeGoXc

anhawkin-summit-56  
024d94dd-ebc4-4163-8d94-ddebc4916302:MIBFLSqfaSLlYx0Ozm3p6Mmc6aPxcaw7mbkz8ZjqzUk8bYr2hEgc4uJRedtOofNm

anhawkin-summit-57  
d40c4793-18b6-4df4-8c47-9318b68df4db:W9GxUsH0JkxPGCrfNJmtL3MfYFsWAuYR6ska03FLlR25F9rvhFN6RC3ZI5Zl1bmq

anhawkin-summit-58  
326dfbd6-28be-492c-adfb-d628be492ce3:LV8pyCdNOBnZWmHsTRiOIoQh3pJPUdqDMmRKPHwyPOP7kIvPRf1D6vwrq1ucjqjA

anhawkin-summit-59  
9ee04690-4f86-4649-a046-904f86d6491c:9mj3MWcYl13pyhziYfIaGwGiB6x4l8hE479ifg8gXT6wrimlLROWbWHoMk4SFkMF

anhawkin-summit-60   
6d88b525-0e53-4763-88b5-250e53376349:UouOVpwxbUfh9CrKCMXTF2xMNdKdnS10GtJQOQpyNjrgeer5HthuXikSvHStYica

anhawkin-summit-61  
8bce73e7-1cbf-4105-8e73-e71cbf5105cc:yWxwu6UL5Qo9NpV6AxJwiCWDnCnddqgPuefyf5lovdd6TWUI0iRHz9ncr0pfSoUf

anhawkin-summit-62  
97e57b1c-bc8f-4b7e-a57b-1cbc8fbb7ece:VO07GGxIhfYMpKY8tmBJKhAAHqeUYLjTgr03CmnuEqrj2mEnyO8vvG6Y0iFCmqtf

anhawkin-summit-63  
782eb00d-4a7d-4d6b-aeb0-0d4a7dbd6b4f:LZ7qh3MeWfwDCtZOzSOlHgewL36totHPVntSq12UAFVXpHDAfxDLHHIpbKeOYSAS

anhawkin-summit-64  
6c24bd2b-ff37-4066-a4bd-2bff37c06622:sUqNtLBkmRGFtbV0quO5EnWKLUtqr8ptMe3l8mFc9365WMZ5f157MPUVXl8WWN2Q

anhawkin-summit-65  
332c23fb-10f3-4275-ac23-fb10f3627585:dcZ3oU8GzndO3Wpb7Czo8Hb3VirM54Spyr5AH41YtKewMraRTsRbkKu7WEEDMbri

anhawkin-summit-66  
d1bb03e1-4604-4afa-bb03-e14604aafad0:R0cDprnO2b8z6JtNW7e5549MxeHCB53Ncw9L9hObXokLv68EI0gywjIEXwJvj3KF

anhawkin-summit-67  
1b7cd9ff-7d7e-4fe9-bcd9-ff7d7ebfe992:zmqqpRusa4LGmuS2mDLf6sjZfm5beHN8Ad61ZMSIUErR6iGrvYzz1G8tp9jA0kgU

anhawkin-summit-68  
f4420765-0e9f-47b3-8207-650e9f37b332:KR2CEEsOztxi87asx0Gw6Kz98x5HflPOWHd3tm39AC9BuTDZ237XvBwmCBxyWyKN

anhawkin-summit-69  
63b4fc7c-ae05-4f88-b4fc-7cae055f88ed:0GjTgOxA9B6QDCJ7JRit4IfMHq2DBpZK6U22ebAnjxkVXeErUhb8P64IjKV4D8ng

anhawkin-summit-70  
80d90777-9de6-466a-9907-779de6c66a38:OyefuHga0J5Y8yQ3AJjzL1zQkCPJmsHp8b2ff6tTuN4zMimDspDxDuZeE2MB5fpG

anhawkin-summit-71  
852f17c8-3185-4a34-af17-c83185aa3454:JBDzi4uBklt3iVZXi9gadYHTxrdTWq1ABEmX341H7Rg71acISg0NZdlTkvjClRve

anhawkin-summit-72  
62fbbeab-00b5-435e-bbbe-ab00b5835ee9:ylYFGBqgfuj6FYQAc1V2ZeGxOQemF9XnlP5Ym3CX0pFJZDRLgw7iMxSXMVr5uxhV

anhawkin-summit-73  
b39a61cd-0df1-4d12-9a61-cd0df17d12a9:O527sKt61uTexguSRn8KgOq01W7b4Q0uXbwVdnA5xxfqbFelxwE6kL6F53Jhz7Ey

anhawkin-summit-74  
83dd390f-87e3-49aa-9d39-0f87e369aaf2:6wg4TA9FLmylQzdsPDIbifJSyrhgEyBMqCNzQx2LU5K2F72vRvVCLVLZXitTwuJ2

anhawkin-summit-75  
3fdf902b-0d75-4a32-9f90-2b0d750a3204:Fl1T6m7jCUg2rlENRxy8vh6LPeCf7sLLehzcEDb9WcbWdkqSLbmZq5ON5YrgP4K6

If you haven't already done so make a new folder on the local machine to place runtime files and be in that directory. To keep things simple just run `mkdir techlab24` then `cd techlab24` from your Terminal window then run your `wsk property set` command using your details.

Run `wsk list` and you should see a confirmation of your namespace and entities.

Adobe I/O Runtime’s computing model depends on a number of elements - called entities - that encapsulate aspects of Runtime functionality.

Now open [this link](https://github.com/AdobeDocs/adobeio-runtime/blob/master/guides/creating_actions.md) in a new tab and we will go through creating actions on Runtime.

### Quiz Links
[Round One](https://anhawkin.businesscatalyst.com/summit/techlab24-quiz.html)

[Round Two](https://anhawkin.businesscatalyst.com/summit/techlab24-quiz2.html)


### Useful Links
[Adobe Target Node Client](https://www.npmjs.com/package/@adobe/target-node-client)

[Adobe Target Server Side Delivery](http://developers.adobetarget.com/api/#server-side-delivery)



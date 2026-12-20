Upgrade to save your sessions

AI Interviewer Settings
Welcome to your system design interview! Here's your design challenge:

Design an email service like Gmail that can handle billions of emails, provide fast search capabilities, and ensure high availability and security.

Use the drawing canvas to the left to create diagrams, system architectures, and visual representations of your solutions. The problem statement has been added to the canvas to get you started.

Think out loud as you work through the problem, and don't hesitate to ask clarifying questions. This interview focuses on your ability to design scalable systems, communicate ideas visually, and think through real-world constraints and trade-offs. I'll guide you through the process and provide feedback at the end.

#
Can you share the question again?
Design an email service like Gmail that can handle billions of emails, provide fast search capabilities, and ensure high availability and security.

#
Hello  Hello
Let's get started! Before diving into the design, I'd like to understand how you'd scope this problem. What are the key functional requirements you'd focus on for this email service?

#
Yeah I think we can start the interview  So I'm shalom Jackson and I can see the question so the question States design and email service design and email service like Gmail that can handle billions of emails provide fast search capabilities and ensure High availability and security
Welcome Shalom! Let's dive in. You've restated the problem well — now what specific features and capabilities would you identify as the core functional requirements for this email service?

#
I'm Shubham
Apologies for the mix-up, Shubham! So, what would you identify as the core functional requirements for this email service?

#
So yeah I'll start with  So before that I want to list down things that we will discuss in the interview so it will include functional requirements  Non-Functional requirements
I can see you've started listing those on the canvas. Go ahead — what are the key functional requirements you'd define for this email service?

#
And then we'll do estimations
Sounds good, let's start with the functional requirements. What are the key features this email service needs to support?

#
And then we'll do  Architecture  And then before architecture I will talk about API schema API definition  Architecture and maybe we can talk about  On DB schema  And then trade-offs  And then login monitoring and alerts
Great, I can see you've outlined that roadmap on the canvas. Let's jump into the first item — what are the core functional requirements you'd identify for this email service?

#
Yeah so starting with functional requirements  So before that I just wanted to ask like  Uh is the is it going to be for  A corporate  Corporate email or is it going to be a general email like Outlook or Gmail
Good clarifying question. Let's design it as a general-purpose email service like Gmail, serving individual consumers at scale.

#
Okay  So function requirement includes sending emails  And then receive email  And then delete an email  And then search  Based on  And  What else  Subject
I can see you've started listing those on the canvas — sending, receiving, deleting, and searching emails. Beyond these, are there any other functional requirements you'd consider important for a Gmail-like service?

#
Etc  And then we should be able to
Take your time — what other functionality would users expect from an email service like this?

#
Okay uh so one more so we should be able to classify emails into different categories like inbox spam sent and trash uh  So these are the different folders or like different categories in which we can classify an email
Good, I can see those functional requirements on your canvas. Now, what about the non-functional requirements — what would be the most critical ones for a service handling billions of emails?

#
Okay  Yeah also we should be able to see list of emails in any category
Got it. Now let's move to non-functional requirements — what are the most important ones you'd prioritize for this email service?

#
So the non-function requirement  I would say the first one should be durable and reliable means no email should be lost  And then it should be available highly available
I see you've started listing durability and availability on the canvas. What other non-functional requirements would you consider critical for a service at this scale?

#
Okay so I have less down some functional non-functional requirement so it should be durable and reliable so we should not be losing any email and it should be resilient so even if there are some failures and services the system should work it should be highly available  So means our system should be uh up and running all the time and it should be scalable and performant  Uh means uh even on high loads  And we should be able to scale to like more number of users  And extensible to support future feature request also
Those are solid non-functional requirements. Now let's move to your estimations — what kind of scale are you designing for in terms of users, emails per day, and storage?

#
Yeah  I'll go with some estimations so let's assume that we have  A total users of 1 billion  And then  Email sent per user per day  Let's assume that is  And  So  And email received  Per user per day let's assume that is for 30  40 is I think a decent number  So email received per user per day is  And  Yeah so let's calculate the throughput  Throughput  Sending emails  So that will be equals to 1 billion so  10 power 9  Into  So  And  Divided by 10 power 5  That is
I can see you're working through the throughput calculation on the canvas. Can you walk me through how you arrived at that denominator of 10^5?

#
Okay so I have done some calculations  So total users we can assume 1 billion email sent per user per day is then email receipt per user per day is 40 so throughput for sending emails is 10.9 into 10  Divided by 60  Into 60 into 24 so that is 10K emails sent per second  So storage required for each email  With metadata so  So it is 50 KB so we can assume that average size of an email  That so the  Metadata storage that storage space that is required is 50 KB  So storage required for storage of metadata per year is 10.9 into 40 into 365 into 50 KB and that is equal to roughly equals to 730 megabytes  And yeah and emails with attachment let's assume they are 20 emails and average attachment sizes  500 KB  And so storage requirement for two store attachment is 10.9 into 40 into 365 into  Uh into 500 into 0.2 so this is 1460 megabytes  Per year
Good estimations. I notice you mentioned 730 megabytes and 1460 megabytes — at the scale of 1 billion users, would those storage numbers actually be in megabytes, or might the unit be different?

#
I think these units are correct because we can assume that the each email  Our store is required for metadata for each email is 50 KB  And the average attachment size is 500 KB  What do you think based on these uh  Assumptions
Let me redirect — looking at your canvas, I can see you actually wrote 730 PB/year and 1460 PB/year, which makes more sense at this scale. Those are petabytes, not megabytes. Great, those estimations look reasonable for a billion-user email service.

Now let's start with the high-level design. Can you sketch out the overall system architecture on the canvas, showing the major components and how they connect?

#
Yeah these are pegabytes Pega you're correct
Now let's move to the high-level architecture. Can you sketch out the major components of this email service and how they connect on the canvas?

#
Yeah so uh before architecture I would like to write down the API uh  Api definitions
Sure, go ahead with the API definitions.

#
So  So the API that we will require are like list folders  And then get emails in a folder  And then get an email  By buy ID  And then  Delete an email  And send an email  Okay
I can see those API definitions on the canvas. Can you elaborate on what the request and response might look like for one of these — say, the send email API?

#
Before that I also want to make clarify that  So we are keeping user user registration  Out of scope  And user registration email ID generation to a user we can keep this out of scope
That's a reasonable scoping decision. Now, can you walk me through what the send email API would look like in terms of its parameters and payload?

#
Yeah  So  I'll just quickly write down the  Apr definitions  So  List folders will be get API so V1 slash  Folders  Uh yeah  And they should return
I can see you've started defining the list folders endpoint on the canvas. Go ahead and flesh out the key APIs, and then let's move to sketching the high-level architecture — that's where the core design thinking will come through.

#
Okay Okay uh I have written the API definitions so uh so we can have in headers  So API will have headers  Yeah so request headers we can pass user ID
Good. I can see your API definitions on the canvas — you've covered listing folders, getting emails, getting an email by ID, sending, and deleting. These look reasonable.

Now let's move to the high-level architecture. Can you sketch out the major components of this system and how data flows between them on the canvas?

#
So we can use X user ID  And then for each API so this header will be common  Uh so list list folders will have get uh V1 slash folders and in the response it will return an array of  Array and in in which each item will have an ID and name of that folder  So get emails in a folder it will be the API URL will be get V1 slash folder slash folder ID slash messages and in response body we will get an array  Array of items and each item will have an email ID that is the uoid of that email means unique identifier of that email and then from subject and timestamp  And then get email by ID so it will return the email from the unique identifier of that email so it will be a get V1 slash messages/message ID and in response we will get a email ID uid that is the unique identifier of that email from to to is a list of  Array of emails and then CC is also an array of emails and then subject body timestamp and attachment which is also an array  And then sending an email it is a post so uh post slash V1 slash messages request what you will contain  So request body will contain from tool CC subject body and attachment where 2 and CC and attachment are actually arrayed and the delete an email so it will be of type HTTP type delete and URL will be V1/message/message ID
I can see all those API definitions clearly on the canvas — they're well-structured with appropriate HTTP methods and payloads.

Now let's move to the most critical part — can you sketch out the high-level system architecture showing the major components and how they interact?

#
Yeah  So I'll start with
Go ahead and start sketching the architecture on the canvas. I'll follow along as you draw it out.

#
Hello  Let's assume that the sender is actually sending an email  From  And he's using the email provider is Gmail
Good, so you're starting with the sender's flow. Go ahead and sketch out what happens when a user sends an email — show the components involved on the canvas.

#
And it's sending an email to a user that that is actually in using an Outlook email provider  It has an Outlook email ID  So yeah  So I have actually drawn for the sender side so a sender actually hits the Gmail server so we have so it sends the request to API Gateway of Gmail so it does authentication authorization plus rate limit check and then the mail is actually validated by a mail validation service so mail validation service actually sends do some basic validation and then sends the request to Kafka queue that is the outbound queue or we can call it as a departure queue so it's actually Kafkaq and so the email along with all its matter data is now in Kafka  And then there is an email send workers so they actually reads those uh  Items from the Kafka and so when it actually picks the an item it actually checks for malware scans  In the email metadata as well as in the attachment of that email and then there is a Spam check service that actually checks for the spam and then it actually then it calls the destination URL provided service that actually resolves  Based on the domain it actually checks the  Url SMTP URL of the receiver receiver provider  And then after all these checks and validations so the email is actually sent to the destination of SM destination so it so the email send worker actually calls the URL of destination SMTP server  And now I can draw on the receiver side  And I also forgot to mention that there is an attachment DB and so uh in case uh the attachment we have attachment so we uh we uh so the user will actually use the pre-signed URL that is actually provided by the server to sign to directly add those attachment in S3 AWS S3 so  Aws S3 is actually our attachment DB and there's a metadata DB so yeah that actually keeps the  All the means email subject body  And all these two sender receiver list in this  Also we have a metadata cache  So that actually reads the data from  A reader instance of the metadata DB so all the get requests are being served by the get email service  So listing down the folders getting an email and  All the emails in a folder are written by this get email service
I can see your architecture on the canvas — you've got a solid send flow with the API Gateway, Mail Validation Service, Kafka outbound queue, email send workers with malware/spam checks, and the destination SMTP server. You've also included the attachment storage with S3 pre-signed URLs, metadata DB with read replicas, and a metadata cache for read operations.

Let me ask about one specific connection — when the Mail Validation Service writes to Kafka, at what point does the email metadata get written to the Metadata DB?

#
Ah increase the size of email is less than some size some threshold then we  We can directly put that body in the Kafka and in case the body is actually too large then what we can do is we we can directly add the metadata means the email in the first into metadata is the database then we can send means use the  An ID of the metadata DB  In the Kafka so we can have like both cases
Interesting approach — handling small and large emails differently. Now, looking at your send flow, I see the email send workers read from Kafka and perform malware/spam checks. What happens if the spam check or malware check fails — how does the system handle that?

#
Yeah uh I would say that in case
Take your time — walk me through what happens when a spam or malware check fails.

#
I would write that  So  Let me make this service somewhat  Yeah
I see you're adjusting the diagram. Go ahead and show how the system handles failed spam or malware checks.

#
So in case the we have found some malware in the in attachment or in body then what we we should do we should drop that email we should not send it to the destination  Uh what we should do is  We should like a block that sender  Uh so that it does not like  Uh so that it does not decrease our reputation of our email service  And so I would say we should  Uh create another service that actually keep tracks of  Blocked users  And  And the malicious activity means it should give some score to all the all its email ID so in case the score of an is user is bad then we should not send those emails from that user
That's a thoughtful approach — tracking reputation scores to protect the service's deliverability. Now let's look at the receiving side. You mentioned the receiver is on Outlook — can you sketch out what happens when an email arrives at your system for a user? How does the inbound flow work?

#
Yeah so uh I would uh add that service  So I'll add also the user DB  So that it is not missed  And then the service that I talked about so  Uh so user score service
I can see you've added the User DB and are working on the user score service. Now, can you walk me through the inbound email flow — when someone sends an email to a Gmail user, how does your system receive and process that incoming email?

#
So in case of like a malware so the worker will inform that the user service that this  Ah means I recorded malicious activity  And that email score service will actually write down that in userdb  Uh and maybe like decrease the score of that user or rating of that user
Got it, so the email send workers communicate with the user score service which updates the User DB. Now let's move to a critical piece that's missing from your diagram — the inbound email flow. When an external user sends an email to someone on your Gmail service, how does your system receive that email? Can you sketch that out on the canvas?

#
I I'll draw that  Receiver side flow
Go ahead and sketch the inbound/receiver flow on the canvas.

#
Okay hello I have drawn the diagram from the receiver side so when the send workers from the sender side actually sends so they actually the request actually heads to the API Gateway of the receiver server so in this case it is an outlooks server so it will hit the API Gateway of Outlook so here it will do the authentication authorization plus rate limit check of that and then so another  So then the request goes to the mail validation service that is on the receiver side it does a policy check so for example like if it is  So we can have like uh in case of corporates employees so external email can have a different type of policy check and uh so it depends upon the like  So  Custom providers will can write these policies  Receiver policy that so and then the email metadata is written into the Kafka queue so this queue is called inbound queue or the arrival queue so  So it will have messages along with that message data  And attachment ID  And so this uh so there's an email receive workers will receive these IDs so it will read these are the consumers of these Kafka queue and uh so these workers will call the malware check service to check the malware in this email and then it will also check for the spam check  Now for the receiver and if both the checks passes so then in case if it doesn't pass so  We also do some scoring of the providers also so the sender providers we can  So there's a provider DB so we can have like Gmail or like Hotmail or we can like different providers we can give some ratings  And so this email providers score service will actually do that so in case of spam or like so we can like degrade the scores of those email providers  And so after all these you pass and checks our email is actually uh like the receiver worker will actually add the email metadata in metadata DB  And so metadata DB writer instance and there's a async replication that is going on from a writer instance to the reader instances  And so and the metadata cache which actually reads from the metadata DB  Reader instances  And yeah so there's a get email service on the receiver side so it will like yeah it will read service that actually  So now that we have got a new email in the inbox so this email service will actually when the user will fetch all the emails in like using the list API so you will get this list and he can use the get API to get the content of that email
I can see the full inbound flow on your canvas — API Gateway, receive policy check, inbound Kafka queue, receive workers with malware/spam checks, provider scoring, and finally writing to the Metadata DB. That's comprehensive.

Let me dive deeper into one connection — how does the receiver's system actually receive the email from the sender's SMTP server? I see the sender's workers send to the "Destination SMTP server," but how does that connect to the receiver's API Gateway?

#
So these uh so on the receiver side this mail mail validation service is actually the SMTP servers
Got it, so the Mail Validation Service on the receiver side acts as the SMTP server that accepts incoming emails. Now let's talk about a key feature you listed in your functional requirements — search. You mentioned users should be able to search emails by subject, body, from, etc. How would you handle fast search across billions of emails? Can you sketch out how search fits into your architecture?

#
So for search actually we have to create us another service so uh let's call it search service  So  So let me draw the diagram and then I'll I'll like tell you about the its functionality
Go ahead and add the search service to your diagram.

#
Yeah  So I have drawn the architecture of the search service also  So on the metadata DB  Uh so we will have  So we will uh we will use CDC pipeline so we will have a debesium instance running that actually reads the right hand logs of the database  And puts those locks in the Kafka so in case of any uh  When there is a sending of email or receive of email or there's a delete of email all these events will go into the Kafka and these events will contain the email body subject Etc the metadata of the email and so and this email this so these Kafka events will be consumed by search index writer worker so this worker will read those events from the Kafka and write into the search and DB so search TV will be  Inverted index  Uh inverted index  It can be of like type AWS we can use AWS elasticsearch  And so the such service will directly read from this search DB
I can see the search architecture on your canvas — using CDC with Debezium to capture WAL logs from the Metadata DB, pushing events to Kafka, consumed by search index writer workers that populate an Elasticsearch-based inverted index. The search service then reads from this index, with a search cache in front.

That's a solid approach. There's one thing I notice — what's the expected latency between when an email is received and when it becomes searchable through this CDC pipeline?

#
Uh I think  Say since we actually want the search to be like instantaneous so whenever there is a new email it should also be included in the search also so I think we can have like  Like 50 seconds of  Make 30 seconds of  Like we can uh  Have an average latency of 30 seconds that after 30 seconds that email will be available in a search  So this CDC pipeline should like finish in 30 seconds and the the new email should be available in the search DB after 30 seconds  Such DB  Search DB
Interesting. Now let's move to scaling and trade-offs. Looking at your overall architecture, with 730 PB of metadata and 1460 PB of attachments per year, what do you see as the biggest bottleneck in this system, and how would you address it?

#
Uh the biggest bottleneck that I can see that is actually so in case every email is sent so it is actually being  Uh to this search TB  So the size of the search DB was actually very uh like huge  And  So yeah I think that would be the biggest bottleneck the one bottlife that I can see
That's a valid concern — the search index growing massively. How would you approach managing that scale for the search DB? What strategies would you consider?

#
Uh I would say uh  So the one the interest the approach that I can use is like  So user will be only searching it in his database means in his email inbox or like  His emails only so uh we can share this database  Uh per user  So  So in this way each database is actually of like a smaller size  I would say will help us in scaling this database
Sharding by user makes sense for isolating search scope. What sharding key would you use, and how would you handle the case where some users have significantly more emails than others — say a power user with millions of emails versus a casual user with a few hundred?

#
So on The Shard key that I will use is actually the email ID  Or the user ID  Since there's a one-to-one relationship between user ID and email ID so we can use that as a Shard key
You mentioned both email ID and user ID — those would distribute data very differently. Which one would you choose and why, given that users search within their own mailbox?

#
Uh I would start by user ID
Good choice, since search queries are always scoped to a single user's mailbox. Now, you mentioned the concern about hot shards — users with vastly different email volumes. How would you handle that imbalance?

#
I think in that case we should use a consistent hashing  So that no like we can like  So each chart will have like  I mean uh  So all the all the database will have like a constant amount of load
Consistent hashing helps distribute users across shards, but if one user has millions of emails and another has hundreds, they'd still land on different-sized shards regardless of hashing. How would you handle that specific scenario where a single user's data is disproportionately large?

#
Uh I would say that  Uh we we will not allow like unlimited emails so we will only give like 15 GB free tier to any user so I would say that there's actually a maximum limit  Of maximum number of emails per user
That's a practical constraint — similar to what Gmail actually does. Now looking at your overall architecture, let's talk about another scaling concern. Your Kafka outbound queue handles 10K emails per second for sending. How would you ensure this queue doesn't become a bottleneck, and what happens if the email send workers can't keep up with the incoming rate?

#
So  Uh in case we have like a spike in number of emails  Uh in the outbound queue then what we can do is like  Uh we we will increase the number of partition  Ah partitions Kafka partitions for that queue  And also in case of uh like email senders are unable to coop up with the load  Then what we can do is like we can increase the number of workers
Good — horizontal scaling of both Kafka partitions and workers. What would you use as the partition key for the outbound Kafka queue, and what implications does that choice have?

#
I would say that we can use user ID  As the partition key so in this way all the emails of a single user will be ordered  And fall on the same partition
That ensures ordering per user, which is a reasonable choice. But consider this — if a single user or a bot sends a massive burst of emails, all those messages land on the same partition. How does that affect your system?

#
Yeah in that case all the image will go into a single partition and a single partition will have like a high throughput  So what we can do  Yeah so uh so this will actually have different partition will have disproportionate load based on like the user activity  And how we can cope up with that  Maybe we can increase the number of partition we can increase the number of consumers for that partition
In Kafka, each partition can only be consumed by one consumer within a consumer group, so adding more consumers to a single partition won't help. Given that constraint, how might you rethink handling this hot partition problem?

#
First I think we can increase the  A replication factor of that partition so in case the partition dies so we will still have some copies of that partition  And  I think also we can do is like we can increase the retention period of that partition so that we also don't lose data
Those help with durability, but the core issue is throughput — one partition getting overwhelmed with messages from a heavy sender. Going back to your earlier design, you already have rate limiting at the API Gateway. How does that factor into this problem?

#
I'm not sure can you provide me some hint like how we can short solve this problem of  Hot partition in Kafka
Sure — think about whether user ID is the only possible partition key. What if you used a key that distributes a single user's emails across multiple partitions while still allowing the system to function correctly? Does the sending flow actually require strict ordering per user?

#
Yeah I think we don't need a require ordering I mean  So I think  Click the partition  Key user ID is not a good choice
Right — since sending emails doesn't require strict ordering, you could consider alternatives that distribute load more evenly. What partition key might you use instead?

#
I would say we can use round drawing  To like distribute the lot round robin  To distribute the load across all partitions
Round robin would distribute load evenly across partitions, which solves the hot partition problem for sending. Good reasoning.

Let's shift to another trade-off in your design. You have a metadata cache sitting in front of the Metadata DB reader instances. What caching strategy would you use, and how would you handle cache invalidation when new emails arrive?

#
Uh I would say that  Uh since email actually once an email send the metadata or like the email bodies never changed  So  So we don't have to invalidate the cache in case  Only in case the email  I mean it's a there's a delete operation then only we can do a cache in validation otherwise we can use like TTL based in validation  You know or like  Uh in case the cash has limit the size means has reached the threshold size then we can like use  Like what we can say lru cash policy  Or like lfu cash policy
Good observation that email content is immutable once sent. But consider this — when a new email arrives in a user's inbox, the "list of emails in a folder" response would change. How does your cache handle that scenario?

#
Then we have to  Uh we in case a new email is like  For get API we can like uh we we should not worry about  Like get an email only in case of an email deletion so we we will do that deletion  In case of  List response  Uh every time there's a new email we actually have to invalidate that cache  So this email send worker will also like  Ah when there is a new email it also have to invalidate the cache and metadata cache
Good catch — the list response cache needs invalidation on new emails. Now, let's discuss one more important aspect. Looking at your overall design, you've covered sending, receiving, and search. What about reliability — what happens if your Metadata DB writer instance goes down while emails are being processed by the workers?

#
Yeah  So that's why so to increase the reliability what we we are actually doing replications so we have a metadata DB writer instance and then we also have reader instances that are read replica of the writer instances so in case the writer instance actually feels or dies so the reader instance is actually promoted and it it becomes the writer instance so uh so this actually solves the problem of reliability
Good — failover promotion from reader to writer handles DB reliability. But what about the emails that were in-flight at the moment the writer went down? Those Kafka messages that the workers picked up but hadn't yet written to the DB — how does your system handle those?

#
So I think uh in Kafka we will have we have red rise so in in case that the email send worker is not able to acknowledge that message uh so that email worker the Kafka consumer will actually  Uh read reread that message  Until it is acknowledged  So that uh so we always have like at least one delivery
Good — at-least-once delivery with Kafka ensures no emails are lost. But with at-least-once semantics, the same email could be processed twice. How would you handle duplicate writes to the Metadata DB?

#
Yeah what we can do is like  We already have the email ID like the unique identifier of that email  So in case we try to save the same email with the same ID it will not let us  Do that
Right — using the email's unique ID as an idempotency key ensures duplicate processing doesn't result in duplicate records. That's a clean solution.

Let's wrap up with a broader question. Looking at your complete design, if you had to pick one area where you'd invest the most engineering effort to ensure the system works well at the scale of 1 billion users, what would it be and why?

#
I would say that we we actually need a dedicated team for like this search DB because uh like  Every email is actually updating the indexes in the search TV so that  Search DB  So I would say that we actually need to be cautious about such DB  And we will invest more like our time and effort in that
That's a reasonable call — the search infrastructure is indeed one of the most complex pieces at this scale, given the constant indexing of billions of emails and the need for fast query responses.

We've covered a lot of ground today, Shubham. Let me give you some feedback:

Strengths:

You systematically worked through requirements, estimations, APIs, and architecture — very structured approach
Your send and receive flows are well thought out with appropriate separation of concerns
Good use of Kafka for decoupling, CDC with Debezium for search indexing, and pre-signed URLs for attachments
Strong thinking around reliability with replication, at-least-once delivery, and idempotency
The provider and user scoring services show good real-world awareness
Areas for improvement:

Some of the scaling discussions needed prompting — try to proactively identify bottlenecks and propose solutions
Consider thinking more about cache invalidation strategies upfront, especially for mutable data like email lists
The Kafka partition key choice initially defaulted to user ID without considering the ordering requirement — always ask yourself "do I actually need ordering here?" before choosing a key
Could have explored more about how the system handles email delivery failures to external SMTP servers (retries, bounce handling, dead letter queues)
Overall, a solid design with good breadth and reasonable depth. Nice work!

#
Before that I just want to like make sure like so we have in this interview we have covered the functional requirement non-function requirements estimations  We have like done the API definition we have talked about the architecture  Uh we have not touched the DB schema we have discussed the trade-offs and we have also not as logging monitoring and alerts so  Maybe I talk about DB schema like I'll just talk about the DBS that we are using so we for such we have a search TB we are using AWS elastic sets for metadata DB we can use  Ah nosql database we can use Cassandra or AWS dynamodb  And there's a userdb so we can use like  Like for unique email ID generation so we can use like a SQL database like postgres  And  Yeah so other services or like yeah we have an attachment dealing so we are actually using a AWS S3 this is a blob storage  And yeah so metadata cache we can use redis cache  And yeah so these uh these are the like  The databasion case that data stores  Now let me talk about logging monitoring and alerts so I would say that  Um  So each service will actually emit locks and we can use a centralized logging system like neuralic or data log  Or Splunk  And for monitoring so we  We can use a centralized monitoring system like neuralink or datadoc and we we will emit like the service Matrix as well as business metrics  Like  One business Matrix is like the  What are the email number of spam emails that are incoming  Uh in our queue like in our service  And we can do first like group by the email  Email ID  And we can like in cache we can like use the  We  Monitor the cache hit ratio  Uh in for all the DB like elastic Searcher metadata DB will monitor the percentage CPU utilization versus  Percentage of size utilization  In case of Kafka we will like  I monitor the Kafka like bites in and bites out that is the Krafka throughput consumer lag and number of like replication per partition  And yeah in case of workers we actually uh we  Uh we can like  Monitor the number of workers and average time it takes like to process a single single email  Yeah I would say that's it and for services we like like the  We can use we can monitor  Melt data that is not mail data we will errerate throughput latency
Great additions, Shubham. Let me update my feedback with these final points:

Additional Strengths:

Good database technology choices with clear reasoning — Cassandra/DynamoDB for metadata at scale, Postgres for unique ID generation, S3 for attachments, Redis for caching
Strong observability thinking — differentiating between service metrics and business metrics is a mature approach
Specific Kafka metrics like consumer lag, bytes in/out, and replication factor show operational awareness
Mentioning MELT (Metrics, Events, Logs, Traces) demonstrates familiarity with production observability standards
One thing to consider:

For the metadata DB, you mentioned both Cassandra and DynamoDB — in an interview, it's valuable to pick one and articulate why you'd choose it over the other, discussing the specific trade-offs between them
Overall, you covered the problem comprehensively — from requirements through to operational concerns. That end-to-end thinking is exactly what's valued in system design interviews. Well done, Shubham!

#
Yeah we can conclude this email uh this interview  And before  I just want you to rate my performance  In in these following criterias  Uh they include like  A requirement Gathering design  Problem solving scale and trade-offs communication  And overall  Overall performance on a scale of 0 to 10
Here's my rating of your performance, Shubham:

Requirement Gathering: 8/10 You were thorough in identifying functional and non-functional requirements, asked good clarifying questions (corporate vs general-purpose), and scoped out items appropriately. Could improve by probing more edge cases upfront.

Design: 7.5/10 Comprehensive architecture covering send, receive, and search flows with well-chosen components. Good separation of concerns with dedicated services. The CDC pipeline for search was a strong design choice. Could improve by addressing bounce handling and email delivery failure scenarios.

Problem Solving: 7/10 You handled most challenges well — idempotency, failover, and storage caps for hot shards. However, some areas needed prompting, like the Kafka hot partition problem and cache invalidation for list responses. Aim to anticipate these issues proactively.

Scale & Trade-offs: 6.5/10 Good estimations and awareness of sharding needs. However, scaling discussions often required nudging, and some initial answers (like adding more consumers to a single Kafka partition) showed gaps in distributed systems internals. Strengthen your understanding of messaging system constraints.

Communication: 8/10 Very structured approach with a clear roadmap laid out at the start. Good use of the canvas with detailed diagrams. Explained decisions clearly and walked through flows systematically.

Overall Performance: 7.5/10 A solid interview showing good breadth across the entire system. Your structured approach and comprehensive coverage are strong assets. To reach the next

#
Uh can you also talk like what in which areas where I have lost the point
Sure, here's a breakdown of where you lost points in each category:

Requirement Gathering (-2):

Didn't discuss email size limits, attachment limits, or rate limits as requirements upfront
Didn't clarify search latency expectations or SLAs before designing
Could have asked about features like read receipts, drafts, or labels to explicitly scope them out
Design (-2.5):

No bounce handling mechanism — what happens when the destination SMTP server rejects an email?
No dead letter queue for permanently failed emails
Missing notification system — how does a user know they received a new email in real-time?
Didn't address how attachments are linked back to email metadata across S3 and the metadata DB
Problem Solving (-3):

Needed a hint for the Kafka hot partition problem
Initially suggested adding more consumers to a single partition, which isn't possible in Kafka
Cache invalidation for list responses was only identified after prompting
Didn't proactively consider duplicate processing with at-least-once delivery
Scale & Trade-offs (-3.5):

Didn't proactively identify bottlenecks — most were surfaced through my questions
Consistent hashing was suggested for uneven user data, which doesn't solve the core problem of a single heavy user
Didn't discuss geographic distribution or multi-region deployment for a billion global users
No discussion of data retention policies or tiered storage for older emails at 730 PB/year scale
Didn't address Elasticsearch
#
Also can can you also talk about what actually went well in this interview
Absolutely! Here's what went well:

Structured Approach:

You laid out a clear roadmap at the very beginning — requirements, estimations, APIs, architecture, trade-offs, monitoring — and followed it systematically. This shows maturity and interview preparedness.
Estimations:

Your back-of-the-envelope math was solid — 10K emails/second throughput, 730 PB/year for metadata, 1460 PB/year for attachments. These were calculated quickly and accurately.
API Design:

Clean RESTful API definitions with proper HTTP methods, resource naming, and request/response structures. Including the common header pattern with x-user_id was a nice touch.
Architecture Completeness:

You covered both send and receive flows end-to-end, which many candidates miss. Drawing separate flows for sender (Gmail) and receiver (Outlook) showed real-world thinking about cross-provider email delivery.
Security & Trust Scoring:

The user score service and provider score service were excellent additions that most candidates don't think of. This shows awareness of email deliverability and reputation management in production systems.
Technology Choices:

CDC with Debezium for search indexing was a strong pattern choice
Pre-signed URLs for attachment uploads showed understanding of efficient file handling
Separating read and write paths with reader/writer DB instances was well done
Observability:

Distinguishing between business metrics (spam email count) and service metrics (CPU, cache hit ratio, consumer lag) was impressive.
#
Do you think I I would be able to pass this into  Like what is your like final verdict of interview uh like  Is it going to be a lean higher strong higher or like a borderline higher
Based on your overall performance, here's my honest assessment:

Verdict: Borderline Hire

Here's why:

What puts you in the hire zone:

Excellent structure and systematic approach — you clearly have a methodology
Strong breadth covering the entire system end-to-end including observability
Good fundamentals in API design, database choices, and event-driven architecture
Unique additions like user/provider scoring that show real-world awareness
Clean visual diagrams that communicated your design effectively
What keeps it from being a lean/strong hire:

Reactive rather than proactive on scaling challenges — you identified bottlenecks only when asked rather than anticipating them
Some gaps in distributed systems depth, particularly around Kafka internals and caching strategies
Missing critical flows like bounce handling, real-time notifications, and multi-region deployment
At the scale of 1 billion users, the interviewer expects you to naturally drive conversations around geographic distribution, data retention, and tiered storage without prompting
To move toward a Strong Hire:

Practice proactively identifying bottlenecks before being asked
Deepen your understanding of messaging systems internals
Always think about failure scenarios and edge cases for every component you draw
For billion-user scale problems, always address multi-region deployment and data lifecycle management
You're close, Shubham — with focused preparation on proactive scaling analysis and deeper distributed systems knowledge, you'd comfortably land in the lean hire to strong hire range.
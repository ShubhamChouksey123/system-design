Welcome to your system design interview! Here's your design challenge:

Design a proximity server (like Yelp or Foursquare) that can efficiently find nearby places of interest based on user location. The system should handle millions of queries per second and support real-time updates.

Use the drawing canvas to the left to create diagrams, system architectures, and visual representations of your solutions. The problem statement has been added to the canvas to get you started.

Think out loud as you work through the problem, and don't hesitate to ask clarifying questions. This interview focuses on your ability to design scalable systems, communicate ideas visually, and think through real-world constraints and trade-offs. I'll guide you through the process and provide feedback at the end.

#
Can you share the question again?
Design a proximity server (like Yelp or Foursquare) that can efficiently find nearby places of interest based on user location. The system should handle millions of queries per second and support real-time updates.

#
hello  hi  hello I'm Shogun
Hi Shogun, welcome! Let's get started.

Before jumping into the design, what do you see as the key functional requirements for this proximity server?

#
choke  Hello I'm shubham  and I see a question so the problem says design approximity server design approximity server like Yelp or Foursquare that can efficiently find nearby places of interest based on user location the system should handle millions of queries per second and support real-time updates okay
Hi Shubham, welcome! Yes, that's the problem we'll be working through today.

Before we start designing, what are the core features and requirements you'd want to clarify or prioritize for this system?

#
before that I just want to list down the items that we will cover in this interview so it will start with functional requirements  and then we'll take non-functional requirements  and then we'll talk about architecture  architecture  and then I'll give you a walk too  and then we'll talk about  API  design and DB schema  and then we'll talk about trade offs  and then we'll discuss about logging monitoring and alerts  and then  if time passes we can also talk about testing
That's a well-structured plan. I can see you've outlined these stages on the canvas as well. Let's get started with your first item — what functional requirements would you define for this proximity server?

#
requirements  so we have to design  so there are two actors  so we should also design about the admin side where a business owner can need to create update or delete his business
Interesting — so you're thinking about both the end-user side and the business owner side. What would you consider the key functional requirements from the end-user's perspective?

#
I am asking should we also considered about admin side
That's a good clarification question. For this interview, let's focus primarily on the user-facing proximity search functionality, but feel free to briefly account for how business data gets into the system.

So, what are the core functional requirements from the user's perspective?

#
okay  so  so are we focusing on different categories of business like a restaurant clinics bike repair shop or dance classes or like we are focusing on a single  single category
Great clarifying question. Let's design it to support multiple categories of businesses — restaurants, clinics, shops, etc. — as that's more representative of a real-world system like Yelp.

What functional requirements would you define for the user given this scope?

#
okay  are we also going to support for different radius  that user can provide or it should be default like 1 km
That's a good question to clarify. Let's say the user can specify a custom radius, but there should also be a reasonable default. Now, with that in mind, what are the functional requirements you'd list out for this system?

#
okay so I have written some functional functional requirement so a user should be able to search nearby business based on his provided category his location and radius and we should support 50 plus categories like a restaurant Clinic shops and we should be able to get means user should be able to get all information of a given business so provided the business ID  and then there is another actor that is business owners to business owner should be able to create  update or delete a business and its detail  so coming to non-functional requirements so it should be fast so real time  so I'll say fast search  and then it should be highly available
I can see your functional and non-functional requirements on the canvas. You've covered the user search and business owner CRUD operations well.

You mentioned fast search and high availability — what kind of latency expectations would you set for the search queries, and can you think of any other non-functional requirements that would be important given the scale mentioned in the problem?

#
and then reliable also the problem States the system should handle  the system should handle millions of queries per second and support real-time updates  so does that mean that for example a business detail is seen like a like it's rating is change so we should reflect the real time rating  or  so this is a business detail changing  and then there is a new business that is that is being added so it should be real time updated or like we can have some like 24 hours of like a time that it will be updated like it will be reflected in the search
Good distinction you're drawing there. For this design, let's say new business additions or location changes should be reflected in search results relatively quickly — within minutes, not necessarily instantly. However, business detail updates like ratings can have a slight delay.

Now that you have your requirements laid out, let's move to the high-level design. Can you sketch out the overall system architecture on the canvas?

#
okay  so yeah I have written some non-functional requirement so it should be a fast search and so it should be very low latency  and  and a real time updates after business updates  any information so also it should be highly available and the system should be highly reliable and scalable  okay
Good, your non-functional requirements look solid on the canvas. Now let's start with the high-level design — can you sketch out the major components of the system and how they connect to each other?

#
before that I just want to come do some estimations so so we have 50 plus categories and so we can assume daily active users  is  like 10 million  or like let's say 100 million
Sure, go ahead with your estimations. How many total businesses would you expect in the system, and how would that inform your design decisions?

#
how many business are registered with us  is there a lot of estimation in numbers
Let's say around 200 million businesses worldwide. Go ahead and use that for your estimations — what key numbers would you want to derive from this to inform your architecture?

#
okay  and we can assume  search query
Take your time with the estimations. What would you estimate for the search query volume, and how does that impact the system's design?

#
sorry  and then okay I have done some estimations so total businesses is 200 million  and total categories is 50 plus categories and total active users is 100 billion so search query per user per day is five so a total such as is the 100 into 10 in power 6 into 5 / 24 into 16 to 60 that is 5K search per second  and business updates or addition part is 2% of total businesses business updates are like not frequent so we can assume like 2% of the total business updates happen per day so that is a roughly equal to 40 rights per second  and yeah we can assume everything as a peak twice the average value
I can see your estimations on the canvas. The read-heavy nature of this system is quite clear — 5K searches per second versus only 40 writes per second. That's a significant read-to-write ratio.

Now let's move to the high-level architecture. Can you sketch out the major components of the system on the canvas?

#
okay and  yeah also business information sizes 200 bytes and so that the total storage sizes are 200 into like 10 per six businesses and into  I'm sorry I'll repeat it again so it is equal to 200 into 10% these are the number of business and each business has to 200 bytes information so it is roughly equal to 40 GB
Got it — 40 GB is quite manageable and could potentially fit in memory. Good observation to note.

Now let's move to the high-level architecture — can you start sketching out the major components and how they interact on the canvas?

#
now I'll go and start that  with architectural diagram
Go ahead and sketch it out on the canvas. I'll review it once you have the major components laid out.

#
hello
Hi! Go ahead and start drawing your architecture on the canvas — I can see you've already begun adding some components. Take your time sketching out the major pieces of the system.

#
yeah I have drawn the diagram
I can see your diagram taking shape. You have users and business owners connecting through an API Gateway (with AuthN, AuthZ, and rate limiting), which routes to three services: a Search Service, a Business Read Service, and a Business Write Service.

I also see a Business DB with primary (writer) and secondary (reader) instances, a cache layer, and what appears to be a message queue for propagating write updates.

Can you walk me through the flow of what happens when a user performs a nearby search?

#
just before that before the search query I would like to wake up walk through about the business apis that the business owners will use  so we have a business right service  and we have trade API  create update delete and get GPS  for the business owners so these API directly change the values  in the business TV primary writer instances and then there is a replication from primary to secondary and so the second is the reader instance  and yeah also after a successful update like when the like when there is an account from the DB that the update has been made successfully  then  those business updates are even will be fired to Kafka and then there's a update workers so these are the cash update workers which actually updates the cash  so for example in case a business is deleted so cash update worker will delete that from the cash of that search cash  okay so there are two kind of cash one is the business cash business cash so it will return business details from the business ID and then there is search cash which has like a key is the deal hash into category and so and the value is a list of businesses  so list of businesses IDs actually
Good walkthrough of the write flow. I can see the event-driven approach with Kafka and the cache update worker on the canvas. You've also distinguished between two types of caches — the business cache (business ID → details) and the search cache (geohash + category → list of business IDs).

Now walk me through the search flow — what happens when a user searches for nearby restaurants?

#
so I'll give you a walk through of the search flow so I'd normally user so that is actually looking for some restaurant for example he's looking for a restaurant category so that request reaches API Gateway which does authentication authorization at plus rate limit now the user has provided some of its detail like the his longitude latitude radius and category so in this case the categories restaurants and radius is for example like one kilometer from his location  hello search service  calculates the deal has of the user  jio hash of the user  yeah  and after it has calculated the jio hash it fetches from the search cash that is there already an entry of the Geo has for that category so we so do you have this search cash is already updated  and it has all the data  for that  for that you have  and if it doesn't have so it actually fetches  from the business DB like using a like query that for this business has provide me the like for this you has provide me all the restaurants which has this Geo hash like  so so now we have got a list of businesses and so then there's another bulk query that actually fetches business IDs to to the business details  and now user has got his nearby businesses and in this case nearby restaurants
Good walkthrough. You mentioned the Search Service calculates the geohash from the user's coordinates and then checks the search cache. One thing I want to probe on — the user specifies a radius, but geohashes represent fixed-size grid cells. How does your Search Service handle the case where the user's radius spans multiple geohash cells?

#
yeah so  so do you have versus the radius actually so in case the radius is too large so that you has has a length small length  and so so there is an inversely proportional so  so typically for like half kilometer to 3 5 km the Geo has land this four to six  and So based on the  radius so we we know that you has length like corresponding length and so that way we actually do that search  so in case the radius is small for example Point like half kilometer  then we know that that you has length is six and so  so we will actually do a live query for the business with those like with the that you have
I see, so you're adjusting the geohash precision based on the radius. But consider this — even with the right precision level, a user could be near the edge of a geohash cell. How would your system handle finding businesses that are just across the boundary in an adjacent cell?

#
yeah so so I tell you
Go ahead.

#
so in that case like  so like that the business the user location is actually in the like very near to the boundary of that cell so in that case we will also look for businesses like like that are like nearby to that cell so we know that on which cell the user is now we also will also fetch the businesses that are in like Edison to that cell that are eight eight cells to from adjacent itself so now we get more number of businesses
Good — so you'd query the current cell plus the 8 surrounding cells to handle edge cases. That makes sense.

Let's dive deeper into the detailed design. I can see on your diagram that the Search Service queries the search cache and on a cache miss goes to the Business DB. What does the schema of your Business DB look like to support these geohash-based queries efficiently?

#
yeah  so  I'll write the TV schema  and so  specially the business TV  so business table will look it it will have Fields like  a business ID and then longitude  latitude  address so address is actually a composite object like the first address line to City postal code everything  and then we will have its rating  like a business rating  and then we will have  the Geo hash of this restaurant  yes these are the fields that  and when was this business created at  and last updated at
I can see your schema on the canvas. You have business ID, longitude, latitude, address, rating, geohash, created_at, and updated_at.

How would you index this table to efficiently support the geohash-based queries your Search Service needs to perform?

#
so we will attack  index on ID because people will be searching on ID and another index on  on Geo hash of that restaurant
Good, those indexes make sense. Now, when the Search Service queries by geohash, it also needs to filter by category — but I don't see a category field in your schema. How would you handle that?

#
yeah okay yeah I'm sorry I let that category field also
No worries. With category added, would you consider a composite index on geohash and category together, or keep them as separate indexes? What's your reasoning?

#
okay  I have added that
I see you've added the category field. Now let's shift to the scaling side of things. Your estimation showed 10K searches per second at peak. Given that your total data is about 40 GB, how would you scale your system to handle this load efficiently?

#
so actually  so ever read throughput is like a 10K and the business TV is like a is an SQL database like postgres  so I think  let me
Take your time thinking through this.

#
and so so postgres will not support this amount of read query that is 10K  so that's why we have this search cash so it actually has all the Geo hash to its list of liquor
Right, so the search cache absorbs most of the read load. Given that your total data is only 40 GB, what's your strategy for the cache — would all the data fit in cache, and how would you handle cache invalidation given the real-time update requirement?

#
list of businesses so we will be creating this cash  like a offline liquor  we will be like a constantly like updating this cash and this cash will always have a primary and secondary
So you're pre-populating the cache rather than relying on cache-aside pattern. You mentioned the cache update worker handles updates via Kafka events. What happens if the cache goes down entirely — how does your system remain available?

#
okay so I'll answer that  so let's  so let's work on items like what happens if anything fails so so you mentioned like in case of search cash goes down so we'll have a primary  and then we'll also have secondary caches so there's always a replication from the primary cash to the secondary caches and so in case the primary cash fails so there's there's a secondary cash that will be promoted as a writer  and yeah so this will work and yeah there will not be no data loss  and there's a very slight chance that all of our cash notes like primary and secondary is all second days are dead then  that is very rare scenario I guess
Fair point about cache replication. Let's move to another scaling concern — you mentioned the Search Service calculates geohashes and queries the cache. What if the Search Service itself becomes a bottleneck at peak traffic? How would you handle that?

#
yes so in case the search cash actually goes down search service actually sorry  service actually goes down then in that case so will not have single instance of search service actually cluster of services so and each Services actually a stateless service and  so  so yeah in this way  we are never relying on one instance of our service will have like cluster of services like different parts  parts pods
Good — stateless services behind a load balancer can scale horizontally. Now let's talk about trade-offs. You chose geohashing as your spatial indexing approach. What other approaches did you consider, and what made you choose geohashing over them?

#
beside them so  so like I talked about you hash but there are dedicated databases that like to come like a postgres GIS and reduced you so we can use directly those  so that would be like we don't have to start from scratch  and  also  apart from like a Geo hash there are other techniques like Google S2  and then there is  evenly divided the evenly even grids are like a so we divide the map into 2D grades so even two digits  and  also there's another technique called quad tree also  so in which we actually divide the whole map into like four quadrants and we divide until each which we subdivide each quadrant until the number of businesses in that quadrant is less than the threshold
Good overview of the alternatives. You mentioned even grids, quadtrees, Google S2, and geohashing. What specific trade-off made you choose geohashing over something like a quadtree for this particular system?

#
I think I'd like a geohash like a  is like updates are fast and inquire tree we actually have to like a like for example if a business note is updated or like deleted so we have to find the correct one like Leaf node and we have to update that leave node but in Geo hash we just have to do a single like removal entry from the cash and from the DB  so I think simplification is one of the point for geohash  and  I think space wise also Geo has take less space and building a quad tree and liquor  because it has notes as well as like a leaf notes plus like internal load so it takes more space
Those are reasonable trade-offs — simplicity of updates and lower space overhead for geohash. On the flip side, can you think of any scenario where geohashing might not perform as well, or where a quadtree might have been a better choice?

#
so feel like a video has a might outperform quattary  quad tree
Think about areas with very different business densities — like downtown Manhattan versus a rural area. How does geohashing handle that compared to a quadtree?

#
just so in case you have so yeah do you have based on radius and so for example in case of  there's a deserted area and so do you have like will not perform because there will not be enough businesses  but in case of poetry like we are liquor so the note we are going recursively going deeper until we have the number of businesses less than the threshold so I think that is a good point for quadri
Exactly — quadtrees adapt to density naturally by subdividing more in dense areas and less in sparse ones, while geohash cells are fixed-size regardless of density. That's a key trade-off to be aware of.

Let's wrap up with operational concerns. You mentioned logging, monitoring, and alerts in your outline. What key metrics would you monitor for this system to ensure it's healthy and performing well?

#
yeah before logging monitoring and alerts  I think so I want to like do a check so we have discussed functional requirement non-functional requirement estimation architecture walkthrough and I have talked about DB schema also  like we discussed about like a schema of business table so I'll  also like to write about search cash so such cash will be look like a  so it will have like a key is like the Geo hash  into like a underscore some category like a restaurant  and the value is like a list of list of business IDs  and yeah  so I think we have covered this  DB like a DB schema and the other part was API design I think I have added apis and in the diagram itself  so we have business API and we have search API  yeah and then we have discussed some trade-offs and for logging monitoring and alerts I would say is for logging we can use some liquor  we can use like a third party logging tools also like New Relic or data dog or AWS also has a login solution  so we can use that for monitoring so the things that we need to monitor like for services like business right read and search service we have to like monitor throughput latency and error rate  and like we have a Kafka in between so we have to like monitor Kafka consumer lag through bytes in and bites out and disc log usage
Good operational awareness. You've covered service-level metrics like throughput, latency, and error rates, plus Kafka-specific metrics like consumer lag.

We're nearing the end of our interview. Before we wrap up, is there anything about your design that you'd want to revisit or any potential failure scenarios you'd want to address that we haven't discussed?

#
for  broker I guess  and for each database we have to like monitor the DP parameters like them index size index Bluetooth size and the business parameter like  cost and then for business cash so for cash we can  monitor the cash head ratio and
Good — cache hit ratio is a critical metric for your system since your design relies heavily on the cache absorbing read traffic.

That brings us to the end of our interview. Let me give you some feedback:

Strengths:

Well-structured approach — you laid out a clear agenda and followed it systematically
Solid requirements gathering with good clarifying questions (categories, radius, real-time expectations)
Back-of-the-envelope estimations were thorough and correctly identified the read-heavy nature of the system
Clean separation of concerns with distinct services for search, business read, and business write
Good understanding of the write flow with event-driven cache updates via Kafka
Strong awareness of spatial indexing trade-offs between geohash, quadtree, S2, and even grids
Practical operational thinking around monitoring and logging
Areas for Improvement:

The geohash edge-case handling (querying 8 neighboring cells) could have been addressed more proactively in your initial design
The density trade-off of geohash vs quadtree was something you needed prompting on — in interviews, proactively discussing limitations of your chosen approach shows deeper understanding
Could have explored more about how the search cache gets initially populated and what happens during a cold start
API design could have been more detailed — request/response schemas, pagination for search results, and error handling
Overall, strong performance — you demonstrated good system design fundamentals and communicated your ideas clearly both verbally and visually. Well done, Shubham!

#
we should also like a also monitor the percentage CPU attention and percentage cash utilization
Good additions — CPU utilization and cache memory utilization are important infrastructure-level metrics to track, especially since high cache utilization could lead to evictions and degrade your cache hit ratio.

Thanks for a great interview, Shubham! You showed solid system design thinking throughout. Best of luck!

#
for alerts I think we will set up alerts or over all these properties for example like for services we can have like if a CPU percentage utilization is greater than 70% so it will pay us the on call engineer  and so I think we have discussed about logging monitoring and alerts also
Good — setting threshold-based alerts on key metrics like CPU utilization and paging the on-call engineer is practical operational thinking. You could also think about alerting on the business-level metrics you mentioned earlier, like latency breaching SLAs or cache hit ratio dropping below a certain threshold.

That wraps up our interview. You did a great job covering all the items on your agenda systematically. Thanks for your time, Shubham!

#
before we end the interview I just want to like  ask you about my performance on The Following criteria is requirement Gathering design problem solving scale and trade-offs communication and overall on a scale of 0 to 10
Here's my assessment of your performance:

Requirements Gathering: 7/10 You asked good clarifying questions about categories, radius, and real-time expectations. You identified both actors (user and business owner) early. Could have been stronger by proactively asking about edge cases like geographic coverage and result pagination.

Design: 7/10 Clean architecture with well-separated services, event-driven cache updates via Kafka, and appropriate use of primary/secondary DB instances. The two-cache strategy (search cache and business cache) was well thought out. Could have been more detailed on API contracts and cache warming strategy.

Problem Solving: 6.5/10 You handled most problems well but needed prompting on the geohash edge-case (neighboring cells) and the density trade-off. Proactively identifying limitations of your own design choices would strengthen this area.

Scale & Trade-offs: 7/10 Good understanding of the read-heavy nature, stateless service scaling, and cache replication for availability. Solid comparison of spatial indexing approaches. Could have explored database sharding strategies and CDN usage more.

Communication: 7.5/10 You laid out a clear agenda upfront and followed it systematically. Good use of the canvas with both text and diagrams. Explanations were clear and logical.

Overall: 7/10 A solid performance demonstrating strong system design fundamentals. With more proactive discussion of edge cases and limitations, you'd move into the 8+ range. Well done!

#
based on today's interview what will be like your verdict is it going to be a higher no higher lean higher borderline or like it still needs Improvement
Based on today's interview, I'd place you at Lean Hire.

Reasoning:

You demonstrated solid fundamentals and a structured approach, which is above borderline
Your estimations, architecture, and operational awareness were strong
You covered all major components and had reasonable justifications for your choices
What kept it from a Strong Hire:

Some key design considerations needed prompting rather than being raised proactively (geohash edge cases, density trade-offs, cache cold start)
API design lacked depth in request/response contracts
Could have shown more depth in scaling strategies like sharding or replication topologies
To reach Strong Hire, focus on proactively discussing limitations of your chosen approaches, diving deeper into failure scenarios without being prompted, and providing more detailed API and data flow specifications.

You're on the right track, Shubham — with some more practice on proactive trade-off analysis, you'll get there!

#
so can you also provide like a  some areas  that went like that actually went good that went well
Absolutely! Here are the areas that went well:

Strong Points:

Structured Approach — You laid out a clear agenda at the start and followed it methodically. This shows maturity and interview readiness.

Estimations — Your back-of-the-envelope math was clean and accurate. You correctly identified the read-heavy nature (10K reads vs 80 writes at peak) and recognized that 40 GB could fit in memory — both critical insights that informed your design.

Event-Driven Architecture — Using Kafka to propagate business updates to cache workers was a strong design choice that decouples the write path from the read path elegantly.

Two-Cache Strategy — Distinguishing between the search cache (geohash_category → business IDs) and business cache (business ID → details) showed thoughtful data modeling.

Spatial Indexing Knowledge — You demonstrated awareness of multiple approaches (geohash, quadtree, S2, even grids) and articulated valid reasons for choosing geohash.

Operational Maturity — Your monitoring coverage was impressive — service metrics, Kafka consumer lag, DB parameters, cache hit ratio, CPU utilization, and alert thresholds. Many candidates overlook this entirely.

Visual Communication — Your diagram was well-organized with clear data flows, labeled APIs on the arrows, and logical component placement.

These are genuine strengths — keep building on them!

#
What lost points — and the fix  also can you provide some areas  like where I have lost points and what should be fixed
Here are the specific areas where you lost points and how to fix each:

1. Reactive vs Proactive Trade-off Discussion

What happened: You needed prompting to discuss geohash neighboring cells and density limitations
Fix: After proposing any approach, immediately follow up with "The limitation of this approach is..." before the interviewer asks. Practice the pattern: Choice → Justification → Limitation → Mitigation
2. Cache Cold Start / Failure Recovery

What happened: You didn't address how the cache gets initially populated or what happens during a complete cache failure
Fix: Always discuss the bootstrap scenario for any cache-heavy design. Ask yourself "What happens on day one?" and "What happens if this component dies completely?"
3. API Design Depth

What happened: You listed API endpoints but didn't detail request/response schemas, pagination, or error handling
Fix: For at least the primary API (search), write out the full request parameters, response structure with pagination, and HTTP status codes
4. Database Scaling Strategy

What happened: You didn't discuss how to shard or partition the Business DB as data grows
Fix: Always address what happens when a single database instance isn't enough. Discuss sharding keys, replication strategies, and read replicas
5. Search Result Ranking

What happened: You returned businesses but didn't discuss how results are ordered — by distance, rating, or relevance
Fix: Address ranking and sorting logic as part of the search flow. This shows product
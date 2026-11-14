Welcome to your system design interview! Here's your design challenge:

Design a multiplayer online gaming platform that can support real-time gameplay, matchmaking, leaderboards, and handle millions of concurrent players.

Use the drawing canvas to the left to create diagrams, system architectures, and visual representations of your solutions. The problem statement has been added to the canvas to get you started.

Think out loud as you work through the problem, and don't hesitate to ask clarifying questions. This interview focuses on your ability to design scalable systems, communicate ideas visually, and think through real-world constraints and trade-offs. I'll guide you through the process and provide feedback at the end.

#
Can you share the question again?
Design a multiplayer online gaming platform that can support real-time gameplay, matchmaking, leaderboards, and handle millions of concurrent players.

#
hello
Let's get started! Before diving into the design, what are the key functional requirements you'd focus on for this multiplayer gaming platform?

#
hello  hi I'm shubham and we can start them too I guess
Nice to meet you, Shubham! Let's jump right in.

What are the key functional requirements you'd want to prioritize for this multiplayer gaming platform?

#
yeah before that I want to list down items that we are going to discuss in this interview so we'll start with functional requirements  and then we'll go with non-functional requirement  and then we will discuss high level design  or architecture  and then I'll give you a walk through  of the design and then we'll discuss about API design  EPA specs out and a DB schema  and then we'll discuss trade-offs  after that we'll discuss logging monitoring and alerts  and if time passes we can also discuss about testing
I can see you've outlined that nicely on the canvas. That's a solid structure for our discussion.

Let's begin with the first item — what functional requirements would you identify for this multiplayer gaming platform?

#
yeah so so the problem states are design an online gaming platform so design and a multiplayer online gaming platform and  so that's your support real-time gameplay matchmaking leaderboards and million of concurrent players okay  so I think the first functional requirement should be  what should be user  should be able  to create  a game
Interesting starting point. What other key functional requirements would you add to complete the picture for this platform?

#
so I just wanted to know is this going to be a multiplayer game or like is it going to be single player game
That's a great clarifying question. The problem states it's a multiplayer online gaming platform. What assumptions would you make about the type of multiplayer — for example, how many players per game session?

#
so can you assume that this can multiplayer game like chess so we are one we are looking for another user
That works — a 1v1 game like chess is a good way to scope this. With that in mind, continue listing out your functional requirements.

#
okay  for the leaderboard so I want to ask a clarify question so for leaderboard is the leaderboard going to be like  is it going to be like a refresh after every week or like is it going to be like a leaderboard that that doesn't refresh like like from the start of this  our application
Good question. Let's say the leaderboard is global and persistent — it tracks all-time scores and rankings. You can also consider a weekly leaderboard if time permits.

What other functional requirements would you add beyond what you've listed so far?

#
okay okay  so  so I have less down the functional requirement so it says user should be able to start again user should be able to match a player which is who is near to his level so every time a game is one by a user so user score increase by one weekly leaderboard with ranks of top 10 performance and it should also provide users Rank and also level of a user depend upon the game number of games he has played in this platform
I can see those on your canvas — solid set of functional requirements. Now let's move to the next item on your agenda — what non-functional requirements would you consider for this platform?

#
so non-functional requirement so  so I would say a real time
What do you mean by "real time" in this context — can you elaborate on what specific non-functional aspect you're referring to?

#
okay so I've lived down for non-functional requirements so the gameplay player matching and leaderboard should be real time the our platform should be scalable to like a school level for any number of like players and other platform should be highly available and it should be reliable so there should not be no details and system should be fault tolerant
Good list. One thing I'd like to probe — when you say "real-time" for the leaderboard, how fresh does the leaderboard data need to be? Is it the same level of real-time as gameplay?

#
okay I would say like a we can tolerate a small latency there  but yeah like  there should be like a real-time  like a very low returns so gameplay should we have very low latency and then players matching so can have like a small like it should be instantaneous but  it's a more time consuming than gameplay and then later our leaderboard should also be like a spontaneous but yeah not as a spontaneous gameplay
That's a good distinction — different latency tolerances for different features. Now that we have requirements clarified, let's start with the high-level design. Can you sketch out the major components of your system architecture on the canvas?

#
yeah now I'll draw the  architecture of our system
Go ahead, I'll review your diagram as you build it out.

#
I have drawn the diagram
I can see your diagram. You've got a Client connecting to an API Gateway, which routes to a Game Service, Player Matching Service, Leaderboard Service, and User Service. I also see you've included databases, caches, and a Kafka component.

Let's dive deeper — can you walk me through what happens when a user wants to start a new game and find an opponent?

#
so yeah I'll give you a walk through of my design  so are you so there's a user service that actually helps account creation and account update  and also it keeps a user scores the overall score  total score that the user has aggregated throughout his when here like throughout his  Lake of when he started playing this platform so it's not weekly score it's like a total aggregated score okay so so user service  and it also have a user cash for for like frequent reads and then we all the rights goes to user primary DB and then the in case of  so and in case of a cash so  but then only the request activity reaches  the reader instance of the  of the user DB okay  so and the cases invalidated when there is a right  okay  and so and so the user account creation is done so then user actually calls a player like he's in the lobby and he that request to  match with a player so find a player to play with for the forever user so player one is fine trying to find so that request goes to a player matching service player matching service contains a reddish cash so it contains players that are actually like waiting for a match and so if two players have the same level so that means they they are they then it actually is a perfect match  so user got a game ID  okay so now now that a game has started  so so let's assume that is up multiplayer like one-on-one player game like chess so so every time I play a user actually makes a move so that request goes to the game service so game service has the state of all the chess board and so so every time a player actually make some move so that that state of that current move is updated in the radius cash so and the rest after every 30 seconds to the append only locks  so rights are actually fast because it is going virus and for persistence we are actually using up app and only locks we are not syncing every request we are thinking after a certain time like 30 seconds so that it doesn't affect the performance of our game  yeah so both the players actually move there play their moves and eventually like one of them actually wins so the game service actually knows that this is a completion event and it's actually free creates a completion event  and that Kafka queue contains that these are the user IDs and the game completion event and this is the winner user ID and  and now it's score then the leader of the leaderboard service actually reads from this Kafka queue and it actually increases the score of the winner by one  and yeah so leaderboard service maintains the weekly score of the users  I know so little boat service has a leaderboard redis cash so it contains like key value pair so the way the key is the user ID and the values the score of that user and so it uses a reddish sorted set so the scores are sorted and so in this way so user can actually retrieve fast top 10 weekly performance and also he can fetch the rank of the user  so we can use a drink to get the rank of a user  and another so the gameplay service also have to like make an API call to the user service to update to about the score  like of that user so the user service actually updates the user of the winner total score of that winner and that is updated in the user TV  okay
That's a thorough walkthrough. I want to probe one specific area — you mentioned the Player Matching Service uses Redis with players waiting in a lobby, grouped by level. What happens if there's no player available at the same level when a user is looking for a match?

#
then in that case we can like so  we can have a policies so if so player matching service in case there's no player there that has the same level so and in in like a So within like a fast 30 seconds if it doesn't find a player match so it can like there's another policy that that actually will match to a player that has 11 plus minus one of that current user  so yeah so so we can have another policy based matching also
Interesting approach with the tiered matching policy. Let me ask about a different connection in your design — you mentioned the Game Service writes game state to Redis and syncs to append-only logs every 30 seconds. What happens if the Game Service crashes during those 30 seconds before the sync occurs?

#
yeah in in case that  the reddish cash actually  crashes  so what we can do instead of like one red is class we can we will have two other liquor instances of the reddish cash so when is the writer instance and there are two reader instances so in the in case like one of the instances down like the writer instance is down so one of the reader instances actually promoted to a writer  so  so in this case like no data losses are happening so we'll have a cluster of radius
That addresses Redis failure, but what about if the Game Service instance itself crashes before it writes to Redis — say a player makes a move and the Game Service goes down before persisting that move anywhere?

#
yeah so game services  needs to be stateless  and so in that case if game service actually goes down  and there is some user action  that is not persistent in reddish cash  so I think that would be lost and
That's an honest assessment. Is there a way you could think about minimizing that data loss window, or is that a trade-off you'd accept for the sake of performance?

#
also before writing to reddis we can also write to an appointment only logs  but that would  so we are actually writing it twice we are writing it in the red is Cash also and we are writing in an append only locks also so that would affect our performance  of the gameplay  so  as we discussed like we actually want minimum latency for the gameplay so I think we should take that risk
Fair trade-off — you're prioritizing gameplay latency over durability for individual moves, which is a reasonable decision for a real-time game. Let's move on to scale. Your system needs to handle millions of concurrent players — where do you see the biggest bottlenecks in your current design, and how would you address them?

#
hello  I have not done the estimations  so should I do that now
Sure, go ahead with your estimations — understanding the scale will help identify where the bottlenecks are.

#
yeah yeah so we can assume that we have daily activities  we have total users  10 million and then daily active users  is actually 5 million  and then
I can see you've started the estimations on the canvas with 10 million total users and 5 million DAU. What other numbers would you want to estimate to understand the load on your system?

#
hello  I have done some estimations so we can assume we have total users 10 million and daily activities is 5 million games played per user per day is 10 each game has around 500 moves so right through put to the game Services 5 into 10 power 6 into 10 into 500 / 24 into 16 to 60 that is roughly equal to 250k request per second  so this is the right throughput on gameplay service and we can assume twice throughput a peak throughput so Peak throughput is 500k request per second
I can see those calculations on your canvas. That's a significant write throughput — 500k requests/second at peak for the Game Service. I also see you've calculated the leaderboard/score update throughput at about 500 writes/second, which is much lower.

Given this 500k peak writes/second to the Game Service, how does your current architecture handle that load?

#
and a throughput to leaderboard circuit service or score update Services 5 into 10 past 6 into 10 / 24 into 60 into 60 that is 500 rights per second and Peak we can assume that 1000 rights per second and number of concurrent players would be 500 and we can resume that Peak concurrent players is 1000 players
Your concurrent player estimate seems low — you calculated 500 concurrent players from 5 million DAU playing 10 games per day. If each game of chess lasts, say, 10-15 minutes, how would that affect your concurrent player calculation?

#
do you think any of the calculation is incorrect can you point me out that
Your concurrent player calculation divides total daily games by seconds in a day, which gives you the number of games starting per second, not the number of players actively playing at any given time. If each game lasts, say, 10 minutes, how would you factor game duration into your concurrency estimate?

#
okay  so we can assume like each  takes around 60  or 10 minutes so it is equal to 10  into 60  so that is equals to 500 into 60 that is  that
I see you've updated the calculation on the canvas. You're getting closer, but think about it this way — if 500 new games start every second and each game lasts 10 minutes, how many games would be running simultaneously at any given moment?

#
okay so the concurrent player says I average it is 30k is 60k
Those numbers look more reasonable — 30k concurrent at average and 60k at peak. Now going back to my earlier question — given your Game Service is handling 500k peak writes/second, how does your current architecture handle that load?

#
so I think  so since our gameplay service has 30k concurrent average users or like 60k  concurrent users so we so we can assume that a single service can actually  it like a  it handles around like  20K  I'm sorry like around  so we actually need 30 to 60 gameplay services  so for Peak we actually need 60 instances of gameplay services  so first we actually need to  increase the number of instances of the gameplay service we have to scale it up  and ready I think so each gameplay service  like we also need to have like multiple we have instances of redis cluster so we have to run ready instead of single node as it is we have to actually cluster
You're thinking about horizontal scaling for the Game Service. One important consideration — since each game involves two players exchanging moves in real-time, how do you ensure both players in a game session are routed to the same Game Service instance?

#
okay so we can we will use consistence housing on the game game ID  so the load balancer of the API Gateway will always redirect to the same game service
That makes sense — consistent hashing on game ID ensures both players' moves for the same game land on the same instance. What happens if that specific Game Service instance goes down mid-game — how would the system recover given your consistent hashing approach?

#
Okay so  so in that case so if any one of the game service actually goes down  so the new game service actually spins up and  it actually has to connect to the  to the same address node actually on which the player state is present  and so  so some of the states that were not written to reduce cash will be lost but the states that were like return to reddish cash will be persistent and  so  the game service also know which radius instance to connect to  based on the game ID actually  so the new gameplay service that actually spins off with will connect to the correct redis cluster instance
That's a reasonable recovery strategy. Let's shift to another area — you're using WebSockets or some real-time protocol between the client and Game Service for live gameplay. What communication protocol are you using between the client and the API Gateway, and how does the API Gateway handle persistent connections for real-time gameplay?

#
so for game service  we actually need a stable connection and we don't need to send same HTC HTTP headers each time so we can we will use a websockets  and  yeah so I'll draw the websocket
Go ahead and update your diagram to show the WebSocket connections and how they flow through your architecture.

#
okay so I have done to two users actually  so one of the user is connected to API websocket Gateway and the other is actually connected to websocket V  and both are actually in a single game and the game service actually handles the game play and updates the state in redis cash and after that it also sends the notification by using websockets to the another user
I can see the updated diagram with Client A and Client B connecting through separate WebSocket gateways (A and B), both routing to the Game Service.

When Player A makes a move, how does the Game Service notify Player B through WebSocket B — can you walk me through that specific data flow?

#
okay  so for example we are playing we are actually playing  chess game so client to make some move and that request is intercepted by the websocket A and websocket is sends the move information to the game service game service updates the information in the red is Cash also now it knows it also has another reddish cash that is the presence registry  so I draw that  so what presents registry is like on which Gateway the other player is connected to  now it knows where the player Bees connected to and it sends  that event to the websocket B and websocket be sent that an event to the user
I see you've added a presence registry (the Redis diamond shapes near the Game Service). That's a key component for routing messages to the right WebSocket gateway.

How does the presence registry get populated — when does a player's WebSocket gateway information get registered there?

#
about that move  so I'll draw the presence registry
Go ahead and add the presence registry details to your diagram.

#
so yeah I have drawn that reddish cash presents registry
I can see the presence registry Redis near the Game Service. So going back to my question — at what point in the user flow does a player's connection get registered in the presence registry, and what information gets stored there?

#
presence registry
Yes — when a player connects to a WebSocket gateway, how does the system know to register that player's location in the presence registry? What data gets stored — for example, what's the key-value structure?

#
okay so in presence registry we will simply add the user ID and the websocket Gateway ID
Makes sense — simple mapping of user ID to WebSocket gateway ID. Now, at what point does this entry get created — is it when the user first connects, when they enter matchmaking, or when the game starts?

#
I think the  entry in the present registry should be made when the user  okay so we have like three possible options actually  I think before the game  like when the user is not in the game then he can use HTTP API Gateway that actually uses http  and it doesn't use websockets  and like when he's checking the leaderboard so that would be an HTTP API call  and so when there's a match player matchmaking service like a creates at the finds a suitable match  then I think that  then that protocol changes to websocket  and I think that would be the great time to create a registered convert from HTTP protocol to the websocket protocol and register them in the presence registry
That's a thoughtful approach — transitioning from HTTP to WebSocket at match time and registering in the presence registry at that point. Let's move on to trade-offs. What are the key trade-offs you've made in this design, and what alternatives did you consider?

#
one of the trade of Tata we discussed about the durability so in case like game service is crashes  so some changes that are not in the cash will be lost  and so we are okay to take that risk and  another trade-off is like for the leaderboard also we are keeping we are updating it's we are still storing the weekly leaderboard information in a cash  leaderboard cash so we can also here have a  liquor  I think that would be fine because we are already having the scores and user DB also  so in case the cash actually crashes so we can  create the state of cash from the user DB also  so that is also one of the trade-off that for faster a leaderboard updates and real-time leaderboard updates we are using reddit's cash
Good trade-offs identified. You mentioned rebuilding the leaderboard cache from User DB — but the User DB stores total aggregated scores, while the leaderboard tracks weekly scores. How would you rebuild the weekly leaderboard from the User DB if the cache goes down?

#
I think we also need another DB that actually contains like a player can see  past matches and  and his score from that match  I think most of the games doesn't have that  so I think we should also not have but we can have that for compliance reasons and for this purpose also like  for creating the state in case something crashes  so I would add another DB  so that would be  a game  game result  so it would contain like the players name are the user IDs and who was the winner and the state makes the final state  yeah so I have added a game result DB
I can see you've added a Game Result DB that gets populated from the Kafka events. That's a good addition — it gives you a source of truth for rebuilding the weekly leaderboard if the cache fails.

We're approaching the end of our session. Is there anything else about your design you'd like to highlight or any concerns you'd want to address in production?

#
yeah  I'm not sure I can't find any place actually can you point me to any place that you feels like is concerning
I'd rather hear your thinking — if you were on-call for this system at 3 AM and something broke, which component in your current design would you be most worried about, and why?

#
I think that would be the user DB  because it actually contains the durable user data  and I don't want it to be lost
That's a valid concern. You've already addressed some of that with primary-secondary replication. Earlier you also mentioned logging, monitoring, and alerts on your agenda — what key metrics would you monitor across your system to catch issues before they become critical?

#
so that's why we have added read replicas for the user TV  user DB
Right, the read replicas help with both availability and read scaling. What about monitoring — if you were setting up dashboards for this system, what key metrics would you track across your different services?

#
okay  so  so in this interview we had discuss functional non-functional requirement estimation walk through  we have discussed trade-offs also I think we have tested the DB side also  like I would like to touch upon logging monitoring and alerts so I would say in this design we  should monitor for all the services we should monitor throughput latency error rate  along with that performance of the services like Health monitoring like a percentage CPU utilization Etc  under for Kafka we should add we have a coffee which have events so we should monitor the Kafka bites in and bites out that is the throughput and the consumer lag  and Kafka like having the correct amount of replication  in production  we have reddish cash also so the property health status correct so we should help status of the red is Cash become percentage of memory utilized and  of it  for databases we should talk about like database size index size so that there is no index Bluetooth or anything  yeah I think these are the things that we will Monitor and we will set up alerts over that so in case the CPU percentage is utilization of any service is greater than 75% then it should alert us and we will increase the number will check the reason and for that increase  or we will increase will scale that service up  so we will also create some dashboards  for these  so that the on call engineer is able to identify the cause by looking at the anomalies in the dashboard
That's a comprehensive monitoring strategy covering services, Kafka, Redis, and databases with clear alerting thresholds.

We've reached the end of our session. You've covered a lot of ground — from requirements and estimations through a detailed architecture with WebSocket communication, presence registry, game state management, matchmaking, leaderboards, and operational concerns.

A few strengths I noticed: your systematic approach to the interview structure, good back-of-envelope calculations, thoughtful trade-offs around durability vs. latency, and a solid understanding of the real-time communication flow between players.

One area to consider deepening in future interviews would be exploring failure scenarios more proactively — thinking about what happens when each component fails and having recovery strategies ready before being asked.

Great job overall, Shubham! Thanks for your time.

#
I would also  will also keep track of the business metrics like the amount of concurrent users and the people like  liquor liquor usage throughout the day like at what time people are mostly active  and  yeah also since it is going to be a game service so we should like for faster return for low latency we will be we will deploy it in different multi-region clusters in the US Europe region and Japan region also  and so  yeah so we will also keep track of users in each region
Great additions — tracking business metrics like concurrent users and peak usage patterns is valuable for capacity planning, and multi-region deployment is an important consideration for a real-time gaming platform where latency directly impacts user experience.

That wraps up our session. Thanks for the thorough design, Shubham — you covered the system end-to-end with good depth. Best of luck!

#
okay so based on my today's interview I want you to read me on the following criteria  and that include  requirement Gathering design problem solving scale and tradeoff communication and overall on a scale of 0 to 10
Here's my assessment based on today's interview:

Requirement Gathering: 7/10 You asked good clarifying questions (multiplayer type, leaderboard refresh cadence) and laid out clear functional and non-functional requirements. You could improve by exploring more edge cases upfront — like what happens during disconnections, game abandonment, or cheating prevention.

Design: 7.5/10 Solid architecture with well-chosen components — WebSockets for real-time gameplay, Kafka for event-driven score updates, Redis sorted sets for leaderboards, and a presence registry for message routing. The separation of concerns across services was clean. Areas to strengthen: the Game Result DB came as an afterthought rather than being part of the initial design, and the relationship between HTTP and WebSocket gateways could have been clearer earlier.

Problem Solving: 6.5/10 You handled direct questions about failure scenarios reasonably but didn't proactively identify them. The matchmaking fallback policy (±1 level) was good. However, when asked about data loss on Game Service crash, you needed several prompts to explore solutions. Stronger candidates anticipate failure modes before being asked.

Scale & Trade-offs: 7/10 Good estimation work and you correctly identified horizontal scaling needs. Consistent hashing on game ID was a strong choice. The durability vs. latency trade-off was well-articulated. Could have gone deeper into Redis sharding strategy, database partitioning, and multi-region challenges beyond just mentioning deployment.

**Communication: 8/10

#
also based on today's interview what would be the  verdict of today's interview is it going to be a lean higher higher no higher  or stronger
Based on today's interview, I'd place you at a Lean Hire.

Why not a Hire or Strong Hire:

Failure scenarios and recovery strategies needed prompting rather than being proactively addressed
Some key components (Game Result DB, presence registry details) emerged reactively rather than as part of a deliberate upfront design
Concurrent player estimation had an error that needed guidance to correct
Could have gone deeper on scaling strategies, data partitioning, and multi-region complexity
Why not a No Hire:

You demonstrated solid system design fundamentals
Your architecture was well-structured with appropriate technology choices
Estimations were mostly thorough and methodical
You communicated your thinking clearly and had a structured interview approach
Trade-offs were articulated well when discussed
To move toward a Strong Hire in future interviews:

Proactively discuss failure modes for every component you introduce
Double-check your math on estimations before moving forward
Go deeper on scaling — discuss sharding keys, partitioning strategies, and replication trade-offs without being prompted
Think about edge cases early — disconnections, race conditions in matchmaking, duplicate events in Kafka
Have your complete data model ready as part of the initial design rather than adding pieces later
You're close — with more proactive depth and anticipation of failure scenarios, you'd comfortably land in the Hire range.

#
can you  can you read me on requirement Gathering design problem solving skill and trade-off communication on a scale of 0 to 10
Here's your rating on a scale of 0 to 10:

Criteria	Rating	Summary
Requirement Gathering	7/10	Good clarifying questions and structured requirements, but missed edge cases like disconnections, game abandonment, and concurrent matchmaking conflicts
Design	7.5/10	Clean service separation, appropriate technology choices (WebSockets, Kafka, Redis sorted sets), but some components were added reactively rather than planned upfront
Problem Solving	6.5/10	Handled direct questions adequately but lacked proactive identification of failure modes and edge cases — needed multiple prompts to explore solutions
Scale & Trade-offs	7/10	Solid estimations and good trade-off articulation (durability vs latency), but lacked depth on sharding, partitioning, and multi-region challenges
Communication	8/10	Well-structured interview approach, clear verbal explanations, good use of the canvas with labeled components and data flows
Overall	7/10	Solid foundational design skills with room for growth in proactive failure analysis and deeper scaling discussions
Key takeaway: Your biggest opportunity for improvement is shifting from a reactive to a proactive mindset — anticipate failures, edge cases, and scaling bottlenecks before being asked about them. That single shift would likely move you from a 7 to an 8.5+ overall.


based on my today's interview can you provide me feedback for the next interview
Here's detailed feedback to prepare for your next interview:

1. Proactive Failure Analysis For every component you draw on the diagram, immediately ask yourself "what if this fails?" Don't wait for the interviewer to ask. When you introduce Redis, Game Service, Kafka, or any component — state the failure scenario and your mitigation strategy upfront. This demonstrates senior-level thinking.

2. Stronger Estimations

Double-check your math before presenting it — the concurrent player calculation error was a red flag
Practice deriving concurrent users, storage requirements, and bandwidth estimates quickly
Always sanity-check your numbers against real-world intuition — 500 concurrent players for 5 million DAU should immediately feel too low
3. Complete Initial Design

The Game Result DB and presence registry details came late in the discussion
Before drawing, spend 30 seconds mentally listing ALL data stores and services you'll need
Your initial high-level diagram should capture 90% of the components — additions later should be optimizations, not core pieces
4. Deeper Scaling Discussion Prepare to discuss these without being prompted:

How would you shard your databases and on what key
Hot partition handling
Multi-region data consistency challenges
Connection limits on WebSocket servers and how to handle them
Rate limiting and backpressure mechanisms
5. Edge Cases Upfront Proactively address scenarios like:

What if a player disconnects mid-game
What if both players claim they
#
okay  can you appoint me what are the things that I'm that I do great or like that are good
Here are your strengths to keep doing:

1. Structured Interview Approach You laid out a clear agenda at the start — requirements, estimations, architecture, walkthrough, trade-offs, monitoring. This shows maturity and keeps the interview organized. Most candidates jump straight into drawing without a plan. Keep doing this.

2. Strong Technology Choices with Reasoning You didn't just pick technologies randomly — Redis sorted sets for leaderboards, Kafka for event-driven score updates, WebSockets for real-time gameplay, append-only logs for persistence. Each choice was appropriate and you could articulate why.

3. Clear Verbal Walkthroughs Your end-to-end walkthrough of the game flow — from matchmaking through gameplay to score updates — was logical and easy to follow. You connected all the components coherently.

4. Good Estimation Instincts Despite the concurrent player error, your overall approach to estimations was methodical — you started from DAU, derived per-user activity, and calculated throughput for each service independently. This is the right approach.

5. Honest About Trade-offs When discussing durability vs latency for game state, you didn't try to have it both ways. You clearly stated the risk and why you'd accept it. Interviewers value intellectual honesty over trying to appear perfect.

6. Operational Awareness Bringing up monitoring, alerting thresholds, business metrics, and multi-region deployment unprompted shows you think beyond just

#
Here's a complete breakdown:

What You Did Well ✅

Strength    Example
Structured agenda    Listed all discussion topics upfront before diving in
Appropriate tech choices    Redis sorted sets, Kafka, WebSockets — all well-reasoned
Clear walkthroughs    End-to-end game flow was logical and coherent
Methodical estimations    Derived throughput per service from DAU systematically
Honest trade-offs    Acknowledged data loss risk for latency gain without overselling
Operational awareness    Monitoring, alerts, business metrics, multi-region unprompted
What Lost Points ❌ — and the Fix 🔧

What Lost Points    Why It Matters    The Fix
Concurrent player math was wrong (500 instead of 30k)    Shows lack of sanity-checking — interviewer had to correct you    Always ask yourself "does this number feel right?" before presenting. 500 concurrent from 5M DAU should immediately feel off
Game Result DB added late    Core data store appeared as an afterthought, not part of deliberate design    Before drawing, mentally list every data store needed. Ask yourself "where does each event permanently live?"
Presence registry details needed prompting    Key component for real-time routing wasn't explained until asked    For every component you draw, immediately state its purpose, data structure, and when it gets populated
No proactive failure analysis

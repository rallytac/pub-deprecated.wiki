# Case Study: Load Testing in Amazon Web Services

## Introduction
Customers and partners often ask us for guidance and assistance for setting up testing environments where they can exercise their Engage-based applications, determine what their infrastructure needs to accomodate, set expectations for performance, and estimate costs for supporting user bases.

Here's a case study for a configuration we put together for a partner where they're using Engage-based clients on a variety of platforms connected into a Rallypoint mesh running in Amazon Web Services.

## Architecture
Below is a very simplistic representation of what we created for this test.  We have a bunch of clients (***c1*** - ***cN***), a load balancer, and a number of Rallypoints (***rp1*** - ***rpX***) that make up a Rallypoint mesh.

Clients can be anywhere from 1 instance (***c1***) to whatever number of clients is needed for the test (***cN***).  So, if we were to test with 350 clients, ***N*** would be 350, we'd have ***c1***-***c350***.  All of those clients hit the load balancer which then divies up the connections to the Rallypoint mesh.

Similarly, our Rallypoint mesh consists of one or more Rallypoints.  If we only have one Rallypoint, only ***r1*** would be fired up and running.  As the mesh grows, ***r2*** would come online, ***r3***, ***r4***, and so on.  So, if we have 8 Rallypoints in the mesh, we'd have ***r1***-***r8***.
```

                                          +---+ 
                        +---------------> |rp1| <-------------+
                        |                 +---+               |
                        |                   ^                 |
                        |                   |                 |
                 +-------------+            |                 |
  c1-----------> |             |            +------->  +---+  |
  c ... -------> |Load Balancer|-------------------->  |rp2|  |
  cN-----------> |             |            +------->  +---+  |
                 +-------------+            |                 |
                        |                   |                 |
                        |                   v                 | 
                        |                 +---+               |
                        +---------------> |rpX| <------------+
                                          +---+         

```

## The Mesh
For this project, we created a Rallypoint mesh behind an Amazon Elastic Load Balancer performing simple round-robin assignment of client (Engage endpoint) connections into the mesh.  We created a "gold" image of a Rallypoint machine running Amazon Linux and hosting the Rallypoint executable.  This image is configured to read a file shared across all instances that describes the mesh - i.e. which Rallypoints every other Rallypoint should connect to to establish the mesh.  

This mesh file has new Rallypoint entries added to it as the mesh scales up - i.e. when new Rallypoints need to be added.  And it has entries removed when the mesh scales down - i.e. when Rallypoints are removed from the mesh because the load requirement has diminished.  Every time a new Rallypoint needs to be spun up, we instruct Amazon to spin up a new instance based on this gold image.

At the time of this writing, we are scaling the mesh up and down manually rather than have Amazon Web Services do so automatically.  However, the desire is make that an automatic thing by having Rallypoints passing their individual load metrics to the load balancer.  This is pretty simply done using a simple Linux shell script on each image that periodically reads the Rallypoint's status file to pick up key metrics such as number of clients, throughput, realtime media pathways, and so on.  These metrics are pushed into Amazon Cloudwatch which, in turn, is queried by the Amazon Elastic Load Balancer to determine when to spin up new Rallypoints or, as demand drops off, to take Rallypoints offline.

## Load Testing
To test the load and performance of the mesh, we created another gold image that is also running Amazon Linux but, this time, using our "***engage-cmd***" command-line tool.  Each of these images fire up a test configuration that launches 50 instances of engage-cmd - with each instance of engage-cmd representing a single user.  These client instances are pointed to the load balancer which, in turn, connects the client to an appropriate Rallypoint based on the balancing strategy (currently simple round-robin as described above).

Now, to simulate a reasonably good representation of what one might expect in a real-world environment, we configured engage-cmd to auto-generate and use a mission that consists of a number of groups/channels.  Our thinking here was to have 60% of users on a single active channel, 20% on missions that have 4 active channels, 10% of users on missions with 8 active channels, 5% on 16 active channels, and 5% on missions with 32 channels.

>This means that if I were on a single channel mission, that channel would have up to 29 other members.  If I were on a mission that has 4 channels, there would be up to 9 others on each of my channels, and so on.

Once the instance of engage-cmd starts up - with whatever mission configuration it has - it proceeds to randomly transmit on any of the audio channels it has assigned to it.  Transmission time is anywhere between 2 and 7 seconds, followed by 10-15 seconds of inactivity before it does so again.

Now, in the real world, people are not transmitting all the time in a push-to-talk environment.  In fact, they spend the vast majority of their time *NOT* talking.  This varies by sector. For example: in Public Safety, user talk time is typically about 1.5%, while commercial environments are around double that at 3%. Our general assumption is a little larger than that with a typical user talk time of 5%.  For this load test, however, we assumed that our users are extremely chatty and multiplied our baseline by 5 - resulting in each user transmitting 25% of the time that they use the application.  In other words, in a typical day, our user would spend 75% of his or her time idle, and be talking flat-out for 25% of that time - clearly not exactly real-world but a pretty good number to aim for when doing performance testing.  

>Also, frankly, if we were catering to teenagers with this test, we'd probably have to up the talk time to 65%!

## The Results
There's no excitement in simply just describing what we did.  We've got to tell you how this all worked out... 

Well, the results were terrific!  We decided to see what things would look like if we went with a really low-cost option for the Amazon Linux instance running the Rallypoints.  Specifically, we ran our Rallypoints on pretty small X86 64-bit machines consisting of just 2 Virtual CPUs and 2GB of RAM - so generally about as powerful as a modern-day cell phone ... ***for a server***!!!

While we ran a whole bunch of Rallypoints for giggles, we really just needed very few - 2 in fact.

We then fired up 40 instances of the client (engage-cmd) images.  Each of those ran 50 instances of engage-cmd - resulting in a final user count of 2,000.

Those 2,000 users connected into our little Rallypoint machines at around 20 clients per second, performed all the heavy-duty mathematics necessary for Rallypoint and Engage client authentication, and started yapping away following their automated scripts.

Once everything was cooking with all the clients connected and everyone talking like crazy (***remember we ran this test at 25% TX rate vs a more reasonble 3% or even 1.5%***), CPU utilization on those little Rallypoint machines levelled off to average at around 25%.  

On both machines, memory consumed (including the Linux operating system) came in under 175MB.  So that 2GB of RAM is really not necessary!

### Can you see this ... ?
Here's a screenshot of two SSH terminal windows - one for each Rallypoint.  Both are running the ***htop*** utility showing CPU and memory stats in realtime.  The terminal on the left is split into 3 panes - the top being the htop command, and the two other panes showing the output of a bash script named ***rpstatus.sh***.  This script reads the Rallypoint status file and displays key information.  Columns in the rpstatus display are as follows:

|Column|Description|
|-|-|
|Timestamp|The date and time (UTC) when the stats were recorded.|
|TP Rate|Throughput rate of the Rallypoint - ***in bits per second*** - when the stats were recorded.|
|TP EMA|The smoothed exponential moving average of the throughput rate across the process lifetime.|
|Actv Conns|Number of active network connections - including clients, peers, and multicat reflectors.|
|Tot Conns|Total number of process lifetime network connections - including clients, peers, and multicast reflectors.|
|HRC Rate|Number of health checks per second received from the load balancer.|
|Clients|Number of active client connections.|
|Peer|Number of active peer connections (connections to other Rallypoints in the mesh).|

>NOTE: You may need to open the image in a new tab or window in your browser to actually see the detail.

![image](cs-aws-load-test-01.png)
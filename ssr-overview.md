# Product Brief
Simple Status Reporting (SSR) is a lightweight tool for teams to use to communicate and share status.  It improves over email updates and wiki logs by providing a modest structure to the information and making that information globally visible within an organization.

## What it does: 

* Simple system to collect status updates from individuals.  
* Items on the status report are arranged into categories.  For example worked on during the reporting period, planned for next period and blockers, although there are other categorizations possible.
* Easiy identify whether things worked on are done or still in progress
* Updates can have an exec summary or tl;dr
* Use tagging to track mapping activities to high level objectives ("smart tags"?)
* Nags individuals to submit status
* Status can be entered through web UI and other mechanisms (email?, CLI?, slack post?, IDE plugin)
* Status can be browsed by team, tag, individual
* Status is searchable
* Planning view: what team is currently working on or planning for next week

## Use Cases

These are some high level use cases or requirements to consider for the project.  _At this point they are fodder for discussion. Once we have consensus they should be translated into planning issues and removed from this wiki._

1. In a running deployment of the system a "reporting period" is defined, typically one week.  On the last working day of each reporting period everyone receives a reminder to submit their status update.  This can be done by sending an email or perhaps an SMS or Slack message.  This is an automated behavior.

1. A manager wants to add new team members.  The manager can add one or more people in multiple ways: through a web UI, using curl or a command line tool that communicated with a backend REST service, or by sending a structured email to a specific address.

1. An individual wants to share their accomplishments for the current week.  They can do this by using a web UI, by sending a structured email to a specific address, or accessing a backend REST service directly.

1. Status reports are more valuable when they are more than just prose describing activities.  Links to bugs/tasks in other systems can provide context of course.  To provide more context teams or individuals can define "smart tags" that have their own individual context.  For example, #something could have metadata that defines what "something" is, and perhaps an external link to more information about "something".

1. The context is useful for casual browsing, but more interesting to support searching and structured display of information.  For example: A developer working on JDK 9 Modularity wants to search for anyone "blocked on #JDK9Modularity".  

1. A team leader wants to see what his team is planning to focus on for the next week.  They can find this by browsing current status updates of course, but it should be available via a search "my team's current plans" and perhaps should be surfaced on a simple planning dash.  We should not attempt to take this too far, the intent is not to duplicate agile planning, but just to facilitate open communication among teams.  Perhaps a better use case to consider is a manager who wants to "run interference" for their team and searches for "what is my team blocked on?" so that they can help clear obstacles.

## Technology

_Generally technology choices are driven by the architecture and scale of the problem.  At least, that's a good theory.  Instead we will choose technologies we're interested in learning about and devise the architecture to fit_

That said, the following is written with the _assumption_ that this will be designed as a Web UI backed by microservices with a REST api, with data persisted in a database.  All of which is open for discussion.

Some candidate technologies to consider are listed below.  Implicit in this list are some meta technologies or practices it would be good to learn about.  For example:

   * Push on green (if unit and system tests pass, push live.  Almost certainly used with canaries or red/black deployments
   * Canaries, pushing changes to a subset of production systems and routing only a small amount of traffic there as an additional proof point before a full push to all of production
   * Red/Black (AKA Blue/Green) deployments is having a new set of production instances initiated with the new version being pushed to production.  Traffic is switched over, if no errors or problems then the original production systems can be garbage collected.  Otherwise, traffic is simply re-routed to the original systems as a rollback.
   * API gateways: to handle serving different versions of APIs, and to handle load balancing requests to the correct version of the microservice that is healthy and has capacity to service the request. 

| Area | Technologies |
| --- | --- |
| REST Implementation | Python or Go with appropriate unit test tools.  If we choose Python and a relational DB we might consider using an ORM tool like [Orator](https://orator-orm.com/).  Apparently Go doesn't believe in ORM as there is an impedance mismatch with it's approach to object design. |
| REST API Documentation/Design | [Swagger](https://swagger.io/), possibly [RAML](https://raml.org/) or [Restlet](https://restlet.com/) |
| Microservice Frameworks | For Python: [Flask](http://flask.pocoo.org/) or [Falcon](https://falconframework.org/) or ??, for Go maybe [Go/Kit](https://gokit.io/)? |
| [Service Discovery](http://microservices.io/patterns/service-registry.html) | No idea.  I'm sure there are some, like [Netflix Eureka](https://github.com/Netflix/eureka/wiki/Eureka-at-a-glance), although that is apparently specific to AWS.  The goal of this piece is for "clients" to find a healthy running service with capacity.  It can also help with API versioning, canaries and red/black deployments.  Adding [Istio](https://istio.io/), this might be interesting to incorporate |
| Continuous Integration/ Continuous Deployment | Need one of these... |
| Monitoring | Since this is about learning technology we can choose to do this only if there is a technology we want to explore here.  For example I know we ran into concerns about scaling the time series DB (graphite/whisper), so we might want to try OpenTSDB which is backed by HBase nodes and should be massively scalable.  OpenTracing would be relatively easy to add and fun to help visualize the operation. |
| Databases | Any relational DB would be an easy choice, but probably not useful for searching.  We could use a NoSQL DB like Mongo or Cassandra, which might be enough to support simple searches, or we could look at Elastic as either a supplemental store or the canonical persistence mechanism. |
| Web UI | React or Polymer or Angular.js |

# Design

Note: this design section is just a collection of ideas to help describe the functionality and to list some possible implementation approaches. 

## DB Design

If this is implemented using a relational DB backing store then the logical DB model could look something like this:

![](https://github.com/canonical/DevOrgTools/blob/master/design/QuickDBD-SimpleStatusTracking.png?raw=true)

## No-SQL Design

Since we're interested in using a No-SQL database the design for the DB will be different.  We're considering HBase and Mongo.  Based on reading about HBase, we need to drive the design by how we intend to retrieve the data rather than thinking about Entities, Relationships and Attributes as with a relational model.  

To recap, the data our system will manage has the following characteristics:

* Individuals submit status reports
* status reports consist of exec summary, completed items, in progress items, planned items and blocked items
* Items in a status report can have tags (tags can have a description and a link)
* Individuals have one manager at most
* Assume that people are grouped into teams, which are only identified by a having manager

The data queries we need to be able to support are:

**User Data**
* User login requires fetching matching user record to validate pwd
* Retrieve all users that belong to one team 

**Status Report Data**
* Current update for one person, a team or everyone
* Who hasn't submitted a report for the current period, perhaps by team (manager)
* All updates for one person, one team, or everyone - most recent first
* Current planning items for a person, a team, everyone
* Current blockers items for a person, a team, everyone
* All status details with a specific tag
* Full text search?

This diagram is an **incomplete** data model.  It should support user log in, finding the manager for a user, finding users for a manager, and finding all or the most recent status reports for a user.  Finding reports for a team and tag support are not done yet.

![](https://github.com/canonical/DevOrgTools/blob/master/design/hbasemodelv1.png?raw=true)



###TO-DO: 

1. What would a non-relational data model look like???
2. Logical architecture model?

 



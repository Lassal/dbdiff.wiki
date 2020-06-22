# Tatu-Bola
Is an open source project to versioning relational database schemas.

## Problem
How to verify that the database schema in relational databases are in sync between environments?
How to be sure that the application version tested in Dev will work in QA and PROD?

## Hypotesis
If we think in database versioning we can say that the database has only one branch and one version, the current one. But we can see every change in the database schema as an event, these sequence of events define a database from a point in time to another.
If we have a database schema in time 0 (t0), the diference of it in time 1 (t1) from t0 are the sequence of events that happened between t0 and t1.

Usually to allow that new features be implemented in a database application while we still use it in production we make copies of this database. This allows to keep running the application in production making it available for the users, while we can have a team developing new features, and even another team doing quality assurance of those new features in a third environment.

The basic setup to allow safer development are considered to have the following segregated environments:
  - DEV : a dedicated environment for development, that is not very stable once is being used to make new features 
  - QA  : a environment that is very similar to production in data sets but have the new structures created in DEV for the new features
  - PROD: has the current environment used by the users. Its main goal is to be stable and allow the users to use all the functionalities provided by the application.

When we put it in a timeline we can think in the application doing this flow:

  DEV -> QA -> PROD

this is true, but for only ONE development flow. The business needs usually requiry the companies to paralelize work and create many development flows in parallel. Many development flows with only 3 database copies, each one in a moment in time.

Usually it causes an overhead of control and a lot of trouble to know if all database schema structures that a version of application requires are in place in an environment.


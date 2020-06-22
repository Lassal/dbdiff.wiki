# Roadmap

The DBDiff (current name) will be implement in a incremental way. First the Proof of Concept for the main functionalities will be created to understand how the main mechanisms are going to be built, then the initial design will be infered from those POCs.

The DBDiff has two main flows:
  - Load database objects and serialize then in Git
  - Compare differences between database revisions

The implementation of the first flow creates a Minimin Viable Product because it creates all the revisions and allows to compare revisions using native Git tools. The idea of the second flow is to create a comparison report that shows clearly all database objects changed between revisions and what were the changes, once we have the revisions in place it can be created.

## Features

- Store textual representation of database objects in VCS system. Only Git support by now.
- Map database objects: 
  - Table
    - Columns
    - Constraints
  - Triggers
  - Indexes
  - Views
  - Routines {Procedures, Functions}
- Store each database environment object model in a separeted branch in VCS
- Allow to compare database structure using only VCS tools
- Functionality delivered as Maven Plugin
- Maven goal to generate database versioning (load and store)
- Maven goal to generate comparison report
- Comparison report that shows all detailled differences in a hierarchical manner: from top level structures until properties
- Maven goal to generate a list of DB Schema dependency for apps. Dependencies generate from initial and final revision.
- Maven goal to generate SQL update schema script from one revision to another. Differential script.

-----------------------------------

## Milestones
 - Database schema versioning 
 - Database versioning comparison 

### Database schema versioning : Phase 1

1. Architeture & Design : load db objects in Git - **Target 2020-07-26**
   1. Design common database object model
   2. Design DB agnostic database object serializer
   3. Parallel read of objects considering schemas and object types (and also many connections)
   4. Serialization component to textual form
   5. Design Git object structure serializer
   6. Parallel git serialization in multiple branches
   7. Design for performance
   8. Design for security
   9. Design Maven plugin
   10. Publish Maven plugin
 
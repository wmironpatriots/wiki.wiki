Our team has designated access levels in our GitHub organization:
* Level-0
* Level-1
* Level-2

Here is the base hierarchy of our subteam
```mermaid
stateDiagram-v2
    SoftwareLead --> Mentors/Board
    Mentors/Board --> SoftwareLead
    SoftwareLead --> L2
    SoftwareLead --> L1
    L2 --> L0
    SoftwareLead --> L0
    L2 --> L1
```

# Level-0

Level 0 members are new members of the team, aka, "rookies."

L0 members are given the following permissions:
* Read Access for all org repositories

# Level-1

Level 1 members have all completed onboarding and are considered normal members. The permissions given are as followed:

L1 members are given the following permissions:
* All L0 perms
* Write Access for all org repositories

# Level-2

Level 2 members are the experienced maintainers. 

To get Level-2 access, a member must:
* be a veteran member (participated in one or more seasons with the team)
* apply during offseason

L2 members are given the following permissions:
* All L1 perms
* Maintainer Level perms for all org repositories

--- 

[Home Page](Home)
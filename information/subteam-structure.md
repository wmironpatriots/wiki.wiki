# Subteam Structure
Following the 2025 offseason, our software team has gained a lot of popularity and has grown in size. Where as we used to have an average of 2-3 members per season, we now reach numbers as high as 15. To optimize our development, we've taken the time to restructure our subteam in full.

---

## 1. Access Levels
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

### Level-0

Level 0 members are new members of the team, aka, "rookies."

L0 members are given the following permissions:
* Read Access for all org repositories

### Level-1

Level 1 members have all completed onboarding and are considered normal members. The permissions given are as followed:

L1 members are given the following permissions:
* All L0 perms
* Write Access for all org repositories

### Level-2

Level 2 members are expirenced members who help the software lead maintain and organize the repository.

To get Level-2 access, a member must:
* be a veteran member (participated in one or more seasons with the team)
* apply during offseason

L2 members are given the following permissions:
* All L1 perms
* Maintainer Level perms for all org repositories

---

## 2. Specalized Groups
Our subteam is split into 3 groups during development:
* Superstructure Group (aka soup group)
* Swerve & Autonomous Group
* Localization Group (aka viz group)

### Superstructure
The superstructure group focuses on writing the hardware logic, controls, and commands for robot subsystems. In addition, the soup team is also responsible for tying subsystem logic together with the superstructure class

By default, new members are automatically placed into the soup group.

### Swerve & Autonomous Group
The Swerve & Auton Group focuses on writing logic for our omni-directional drivetrain as well as creating and optimizing autonomous routines. 

The swerve group is available to members who have:
* Completed one season
* Completed up to onboarding D

### Localization Group
The viz group specializes in writing logic for our external vision system. 

This group requires a basic understanding of some linear algebra concepts as well as expirence with the C programming language. Entrance to this group will be given by the software lead.

--- 

[Home Page](Home)
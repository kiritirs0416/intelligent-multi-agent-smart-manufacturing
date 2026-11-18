# 02 – Intelligent Multi-Agent Systems Fundamentals

## 2.1 Introduction to Multi-Agent Systems

A Multi-Agent System (MAS) consists of multiple interacting system elements known as agents.

According to the course definition, an agent is a computer system capable of taking autonomous actions and/or decisions to follow its objectives and interacting with other agents through cooperation, collaboration, negotiation and other interaction mechanisms.

Two essential characteristics of an agent in a MAS are:

1. Autonomous decision-making and action.
2. Meaningful interaction with other agents.

A system containing multiple automated components does not automatically qualify as a Multi-Agent System.

## 2.2 What Is an Agent?

An agent is an independent system element that performs actions or makes decisions to achieve defined objectives.

In the proposed manufacturing system, agents represent production jobs and manufacturing machines.

Each agent has specific responsibilities and interacts with other agents to coordinate production activities.

## 2.3 Fundamental Characteristics of Agents

### Autonomy

Autonomy refers to the ability of an agent to make decisions and take actions independently according to its objectives.

Manufacturing example:

A Machine Agent evaluates its current workload and decides whether it can accept a new production job.

### Objectives

An objective defines what an agent aims to achieve.

Manufacturing example:

A Job Agent aims to get its production order completed, while a Machine Agent aims to manage its workload and process assigned jobs efficiently.

### Interaction

Interaction refers to meaningful communication and cooperation between agents.

Manufacturing example:

A Job Agent requests estimated completion times from available Machine Agents before selecting a machine.

## 2.4 Important MAS Interaction Concepts

### Communication

Communication is the exchange of information between agents.

Example: A Machine Agent sends its availability and estimated completion time to a Job Agent.

### Cooperation

Cooperation occurs when agents work towards a shared objective.

Example: Manufacturing agents contribute to achieving the factory's overall production targets.

### Coordination

Coordination involves organizing the activities of multiple agents to achieve compatible outcomes and avoid conflicts.

Example: Job Agents and Machine Agents coordinate production assignments to avoid unsuitable machine allocations.

### Negotiation

Negotiation involves agents exchanging proposals and reaching agreements.

Example: Machine Agents provide offers for a production job, and the Job Agent selects a suitable offer.

## 2.5 System and Environment

A system is a collection of interacting or interdependent elements integrated into a whole.

A system has:

- A defined system boundary.
- System elements.
- Relationships between elements.
- An external environment.

In this project, the smart factory represents the system.

The production jobs, manufacturing machines and their interactions form the main system elements.

The external environment represents factors such as incoming production orders and changing production requirements.

## 2.6 Micro-Level and Macro-Level Design Challenges

Multi-Agent Systems involve two major design challenges.

### Micro-Level: Individual Agent Design

Micro-level design focuses on building individual agents capable of autonomous actions and decisions.

Manufacturing examples:

- Evaluating machine workload.
- Calculating estimated completion time.
- Accepting or rejecting production requests.
- Selecting a suitable machine for a production job.

### Macro-Level: Population and Collaboration Design

Macro-level design focuses on interactions between agents.

Manufacturing examples:

- Communication between Job Agents and Machine Agents.
- Coordination of production activities.
- Negotiation of machine allocation.
- Resolving conflicting production requests.

Both levels are important for developing a functional Multi-Agent System.

## 2.7 Difference Between MAS and Traditional Systems

### Traditional Centralized System

- A central controller manages production scheduling.
- Machines follow predefined instructions.
- Decisions are made centrally.
- Independent negotiation between agents is not required.

### Multi-Agent System

- Agents have individual objectives.
- Agents make autonomous decisions.
- Agents interact with one another.
- Cooperation, coordination and negotiation can be implemented.

The presence of multiple machines alone does not make a system a MAS. Autonomous decision-making and meaningful agent interaction are essential.

## 2.8 Real-World Applications of MAS

Examples discussed in the course include:

- Warehouse Autonomous Mobile Robots (AMRs).
- Autonomous vehicle platooning.
- Decentralized traffic-light control.
- Smart-grid energy management.
- Distributed industrial and infrastructure systems.

These applications involve multiple interacting entities that make decisions and coordinate their activities.

## 2.9 Application to the Proposed Smart Manufacturing Project

The proposed manufacturing system applies MAS principles through the following agents:

| Agent | Responsibility |
|---|---|
| Job Agent | Requests machine offers and selects a suitable machine |
| Machine Agent 1 | Evaluates workload and processes assigned jobs |
| Machine Agent 2 | Evaluates workload and processes assigned jobs |
| Production Monitor | Observes production performance |

The Job Agent and Machine Agents will implement autonomous decision-making and meaningful interaction.

The Production Monitor will initially function as an observing component. Its implementation as an autonomous agent will depend on whether it is given independent objectives and interaction capabilities.

## 2.10 Key Learning Outcomes

Through this topic, the following concepts have been established:

1. Definition of a Multi-Agent System.
2. Autonomy and independent decision-making.
3. Agent objectives.
4. Communication and interaction.
5. Cooperation and coordination.
6. Negotiation mechanisms.
7. System boundaries and environments.
8. Micro-level and macro-level design challenges.
9. Difference between MAS and traditional centralized systems.

## 2.11 References

- Intelligent Multi-Agent Systems – Lecture 1, Winter Semester 2026, Deggendorf Institute of Technology.
- Course topics: Basic Terms, Multi-Agent Systems, System Theory, Major Design Challenges and Real-World MAS Applications.

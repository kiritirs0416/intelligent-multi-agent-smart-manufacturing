# 03 – Simulation Foundations and Conceptual Model

## 3.1 Introduction

This document defines the simulation foundations and conceptual model of the Intelligent Multi-Agent Smart Manufacturing project.

The project follows the simulation modelling principles introduced in Lecture 2 of Intelligent Multi-Agent Systems.

The objective is to develop a factory simulation using AnyLogic and compare traditional centralized production scheduling with an intelligent distributed Multi-Agent System.

## 3.2 System Definition

The system represents a simplified smart manufacturing factory consisting of:

- Two manufacturing machines.
- Ten production jobs.
- Job Agents representing individual production orders.
- Machine Agents representing manufacturing machines.
- A Production Monitor responsible for collecting performance information.

The system will simulate production activities, task allocation, machine availability and coordination between agents.

## 3.3 System Boundary

The initial simulation focuses on the internal production operations of a factory.

**Included within the system:**
- Production job generation.
- Machine availability.
- Production scheduling.
- Job allocation.
- Machine processing.
- Agent communication.
- Performance monitoring.

**Outside the initial system boundary:**
- Raw material procurement.
- External suppliers.
- Transportation and logistics.
- Detailed robotic movement.
- Financial cost modelling.

These areas may be considered as future extensions.

## 3.4 Model Classification

Based on the modelling concepts introduced in Lecture 2, the proposed model is classified as follows:

| Model Type | Project Classification |
|---|---|
| Static / Dynamic | Dynamic |
| Deterministic / Stochastic | Deterministic baseline |
| Discrete / Continuous | Discrete-event behaviour |
| Modelling paradigm | Agent-Based Modelling |

The simulation will represent changes in production activities over time.

Initially, processing times and job inputs will be predefined to enable a controlled comparison between scheduling approaches.

Stochastic elements may be introduced in later experiments.

## 3.5 Modelling Paradigm Selection

Agent-Based Modelling is selected because the project involves multiple autonomous entities that interact and make decisions.

The agents will represent production jobs and manufacturing machines.

This approach allows us to investigate distributed decision-making, communication, coordination and task allocation.

AnyLogic is selected as the simulation platform because it supports agent-based modelling and Java programming.

## 3.6 Proposed Factory Configuration

| Component | Initial Configuration |
|---|---|
| Manufacturing machines | 2 |
| Production jobs | 10 |
| Job arrival | All jobs initially available at simulation start |
| Machine capacity | One job at a time |
| Machine failures | Not included initially |
| Scheduling | Centralized and distributed approaches |

Both scheduling approaches will use identical initial production conditions.

## 3.7 Simulation Objectives

The main objectives are:

1. Develop a traditional centralized manufacturing scheduling model.
2. Develop an intelligent Multi-Agent manufacturing model.
3. Implement job allocation and machine coordination.
4. Simulate production operations using AnyLogic.
5. Compare both approaches under identical conditions.
6. Identify differences in manufacturing performance.

## 3.8 Performance Evaluation Metrics

The following metrics will be used to evaluate the simulation:

- **Makespan:** Total time required to complete all production jobs.
- **Throughput:** Number of completed jobs during a defined period.
- **Average Waiting Time:** Average time jobs spend waiting before processing.
- **Machine Utilization:** Percentage of available machine time spent processing jobs.
- **Job Completion Time:** Time taken for an individual job to finish.
- **Workload Distribution:** Distribution of production tasks between machines.

## 3.9 Development Methodology

The project will follow these development stages:

1. Problem definition and system boundary identification.
2. Simulation objectives and planning.
3. Conceptual system design.
4. Collection and definition of simulation parameters.
5. Traditional manufacturing model development.
6. Multi-Agent System implementation.
7. Simulation verification and validation.
8. Experimentation and performance comparison.
9. Results analysis and documentation.

## 3.10 Academic Reference

Primary reference:

MRO-12 – Intelligent Multi-Agent Systems, Winter 2026, Lecture Notes 2.

Relevant topics:
- Simulation fundamentals.
- Model classification.
- Modelling paradigms.
- AnyLogic capabilities.
- Simulation modelling process.

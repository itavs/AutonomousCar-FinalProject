# Autonomous Car | OOP Final Project

How can a small RC car respond to changes on the track while still completing reliable laps? This project will explore that question using the front-facing camera and driving system developed in [AutonomousCar-Ex4](https://github.com/itavs/AutonomousCar-Ex4).

**Planning stage.** This repository contains the initial project brief and working guidelines. There is no runnable controller here yet. The scope will evolve as we finish testing the original car.

## Starting point

Assignment 4 focuses on staying within the lane and completing laps. Its development, race records and submission remain in the original repository. Once the car performs reliably, we will record the exact Ex4 revision and its measured performance here. That gives us a fixed reference for evaluating each extension.

## A possible first experiment

Can the car anticipate a bend early enough to slow down? On a recorded first-person video, mark where bends begin and compare those timestamps with the controller's proposed speed changes. Count missed bends and unnecessary slowdowns on straight sections. A track trial would then show whether earlier braking actually improves lane keeping.

This is one candidate experiment. No feature has been selected for implementation yet.

## Project documents

- [Roadmap and candidate experiments](docs/ROADMAP.md) covers the starting criteria, open questions and evaluation plan.
- [Working guidelines](AGENTS.md) describes how to develop, test and document changes while keeping the assignment independent.

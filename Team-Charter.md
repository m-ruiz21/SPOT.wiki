# Overview
The Team Charter will serve as a document to concretely define the team structure and methodologies for the SPOT capstone project.

# Table of Contents
- [Team Roles](#team-roles)
- [Documentation Practices](Documentation-practices)
- [Project Management Methodology](#project-management-methodology)

# Team Roles
## Overview 
Given the technical necessities of the project, and the short time available, there will be 3 teams, each representing a technical area of the project:
- Mechanical Team
- Electronics Team
- Software Team

This will allow team members to specialize in their respective area, while still maintaining a general understanding of the project.
The hope is that this will allow us to streamline our efforts by reducing cognitive overload, excessive context switching, and allowing tasks to be tackled more asynchronously.

However, this does not imply that the teams will work in isolation. Some tasks will demand collaboration and coordination across teams, and every team member should be aligned with the overall project vision. The team composition will also be dynamic and will adapt to the evolving needs of the project. For instance, if the project requires more mechanical work in the beginning and more software work in the end, the teams will be adjusted accordingly.

To achieve this objective, this section will serve as a guide and a reference for defining and assigning roles throughout the project.

## Team Definitions

### Mechanical Team
The mechanical team will be responsible for the mechanical design aspect of the project.   
Essentially, this means they will be responsible for the "body" of the bot and any moving parts.   

Specifically, this includes:
- Choosing of materials
- Defining the build process and workflow
- Generating CAD models
- Designing the drive train, any other moving parts, and the physical layout / bed of the electronics inside. 

### Electronics Team
The electronics team will be responsible for the electrical design as well as integrating those hardware components with the software.

This includes, but is not limited to:
- Choosing the necessary sensors
- Create a software interface for the sensors 

So, for example, when it comes to the directional tugging mechanism, the electronics team will be responsible for choosing the necessary sensors and creating the software that interprets the output from the sensors in a way that is easily ingestible for the software team.
This might take the form of something like a function that returns an object that includes the direction and force excreted by the user. 

### Software Team
The software team will be responsible for the business logic and AI integration aspect of the project.

So essentially deciding the core logic of how the sensor inputs will impact the direction of the robot. 

# Documentation Practices
It is crucial to maintain robust and thorough documentation. This will not only minimize start-up time and maintain a smooth progression of our work, but also facilitate the compilation of the final project report. As such, all project-related information will be documented on the GitHub repository wiki.

The Github wiki will serve as a comprehensive repository of information and will feature: 
- **Team Charter**: This document will provide an overview of our team structure, roles, responsibilities, and the methodologies we adhere to.
- **Technical Documentation**: This will include:
    - **Technical Designs and Explanations**: Detailed descriptions and visual representations of our technical designs, along with clear explanations of how they function.
    - **Reference Guides**: These will include interface references, configuration settings, and any other guides that aid in understanding and using our project's technical aspects.
    - **Quick-start Guides**: If necessary, we will provide guides that offer step-by-step instructions to quickly set up or use certain features of our project.
- **References**: We will provide links to any important documents or websites, such as CAD files, product definitions, etc., that are relevant to our project.

# Project Management Approach
Our project management approach is designed to ensure efficient workflow and clear communication among team members.

- **Milestone Definition**: We will identify major milestones that make up the project. These milestones represent significant stages in the project's lifecycle and will be documented / represented as GitHub milestones made up of issues / tasks.
- **Task Creation and Assignment**: To achieve these milestones, we will create general tasks and assign them on the GitHub Project Kanban board. Each task will be tagged with the relevant sub-team it pertains to and the assigned individual (if it has been assigned) as well as a concise description or user story. This is to maximize the visibility of responsibilities and the current state of the project.
- **Sprint Cycle and Standups**: The entire team will operate in sprints lasting one week. This timeframe allows for substantial progress while enabling us to adapt to any changes or issues quickly. We will conduct standups on every class day to discuss progress, address any issues, and plan for the next steps. These standups will consist of a general team meeting followed by a sub-team meeting, allowing for both overall coordination and focused discussions.
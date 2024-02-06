# Purpose Statement
Given the technical necessities of the project, and the short time available, there will be 3 teams, each representing a technical area of the project:
- Mechanical Team
- Electronics Team
- Software Team

This will allow team members to specialize in their respective area, while still maintaining a general understanding of the project.
The hope is that this will allow us to streamline our efforts by reducing cognitive overload, excessive context switching, and allowing tasks to be tackled more asynchronously.  

Some of these responsibilities may be shared between teams, and members will not be entirely isolated to their respective "specialties". 
This will be covered later, but the idea is for the teams to still remain dynamic.

# Team Definitions

## Mechanical Team
The mechanical team will be responsible for the mechanical design aspect of the project.   
Essentially, this means they will be responsible for the "body" of the bot and any moving parts.   

Specifically, this includes:
- Choosing of materials
- Defining the build process and workflow
- Generating CAD models
- Designing the drive train, any other moving parts, and the physical layout / bed of the electronics inside. 

## Electronics Team
The electronics team will be responsible for the electrical design as well as integrating those hardware components with the software.

This includes, but is not limited to:
- Choosing the necessary sensors
- Create a software interface for the sensors 

So, for example, when it comes to the directional tugging mechanism, the electronics team will be responsible for choosing the necessary sensors and creating the software that interprets the output from the sensors in a way that is easily ingestible for the software team.
This might take the form of something like a function that returns an object that includes the direction and force excreted by the user. 

## Software Team
The software team will be responsible for the business logic and AI integration aspect of the project.

So essentially deciding the core logic of how the sensor inputs will impact the direction of the robot. 
#  Introduction
The following project is part of the Human-Robot Interaction Project at the Individualized Production Chair of the RWTH Aachen University. This part deals specifically with efficiently storing and retrieving planar data primarily generated from interactions with the robotic arm during collaborative projects such as the production of acoustic panels. The database is scalable and can have other data types such as images of the interaction modes. The choice of database is SQLite due to its light nature and scalability feature if need be. It is also chosen because one can work completely in Python with the database. Python is relied upon heavily in this project. 

## Installation and configuration guide:
To successfully run this project there are a few requirements that you need to have on your personal computer which I will list below:
* Python 3 installed and you can find it [here](https://www.python.org/downloads/). You can also find full documentation here and system requirements. 
* SQLite is part of the standard Python 3 library and you do not need to install it separately. You can immediately start using it immediately. Attached is a complete tutorial on the use of Sqlite3 in Python which has everything from installation of Python to a few projects to get familiar with the tool. See it [here](https://youtu.be/byHcYRpMgI4?si=T7Zztoygb9pUE7V-)

## Project description
* In the code section of this GitHub, the first thing you need to familiarize yourself with is the Database.py code. This is the code that has all the code needed to create the database you want. It gives a step-by-step guide on how to create a database, the data structures and close the connection to the database.
*  Once you have created the database, you open the Fabrication-Grammars-Interaction-Modes file in Grasshopper and you familiarize yourself with the full script. The most important part however regarding working with the database is on the extreme left of the script. 


![script](https://github.com/FidelGatimu/HRI_project/assets/44786664/48676595-3ab5-494b-83fb-0aef1dc38866)

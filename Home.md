#  Introduction
The following project is part of the Human-Robot Interaction Project at the Individualized Production Chair of the RWTH Aachen University. This part deals specifically with efficiently storing and retrieving planar data primarily generated from interactions with the robotic arm during collaborative projects such as the production of acoustic panels. The database is scalable and can have other data types such as images of the interaction modes. The choice of database is SQLite due to its light nature and scalability feature if need be. It is also chosen because one can work completely in Python with the database. Python is relied upon heavily in this project. 

## Installation and configuration guide:
To successfully run this project there are a few requirements that you need to have on your personal computer which I will list below:
* Python 3 installed and you can find it [here](https://www.python.org/downloads/). You can also find full documentation here and system requirements. 
* SQLite is part of the standard Python 3 library and you do not need to install it separately. You can immediately start using it immediately. Attached is a complete tutorial on the use of Sqlite3 in Python which has everything from installation of Python to a few projects to get familiar with the tool. See it [here](https://youtu.be/byHcYRpMgI4?si=T7Zztoygb9pUE7V-)
* DB Browser for SQLite and you can find it [here](https://sqlitebrowser.org/dl/). This is however not mandatory and you can view the database on gitbash or the command prompt but this gives the viewing a more friendly UI. Consider the images below where the first one is a view of the database on the terminal and the next image is a view of the same database on db browser after you can decide if you prefer it or not

![1111](https://github.com/FidelGatimu/HRI_project/assets/44786664/a09d33a1-24e8-420b-9fa5-39f01e9cfcf0)

![222](https://github.com/FidelGatimu/HRI_project/assets/44786664/fedb6405-05d3-4dfd-8b9f-bcfa495a8b8c)


## Project description
* In the code section of this GitHub, the first thing you need to familiarize yourself with is the Database.py code. This is the code that has all the code needed to create the database you want. It gives a step-by-step guide on how to create a database, the data structures and close the connection to the database.
*  Once you have created the database, you open the Fabrication-Grammars-Interaction-Modes file in Grasshopper and you familiarize yourself with the full script. The most important part however regarding working with the database is on the extreme left of the script as shown in the image below. 


![script](https://github.com/FidelGatimu/HRI_project/assets/44786664/48676595-3ab5-494b-83fb-0aef1dc38866)

In the attached image you will see the progress of how we attempted to update the database with the plane data from our interaction with the Robotic arm. The test components i.e. test 3, test 4 and so on are a collection of plane values which we want to upload on the database and later retrieve. How you use the Python components to see how they work is you take a Python component attach it to the test components and then run the code as shown below:
![dds](https://github.com/FidelGatimu/HRI_project/assets/44786664/638bf1db-626b-49fe-89b4-7f7c8353ec40)

*  After you open the SQLite browser see if the database was updated or not. Also, note I have attached all the Python components with descriptions so you know which one works and which one does not. For example, as shown below the 2 Python components do not work and you can see in the description put why  they do not work:

![1n2](https://github.com/FidelGatimu/HRI_project/assets/44786664/e50734a4-d868-4396-a757-18e55d2dd82a)

In the next image below you can see that they update the database but one code does not update the database as one row but rather separates the plane values into different rows but this is not what we want. The final image as seen uploads the data as a single unit and therefore the database is updated as a single row. 

![js](https://github.com/FidelGatimu/HRI_project/assets/44786664/d0169f97-3839-414b-9c7c-a0d239813fcb)

The anatomy of the working code to update the database is like so: `import sqlite3
import json
import Rhino.Geometry as rg

# Assuming Intermediate_PLNS is a Grasshopper input variable
# Access the data directly from the Grasshopper input
data_list = Intermediate_PLNS

# Connect to the SQLite database
conn = sqlite3.connect(r'D:\Courses\Python projects\Robotic Fabrication Database\Robotic Fabrication\kuka.db')
c = conn.cursor()

# Specify the table name and column name
table_name = 'robot_data'
column_name = 'label'

# Create a list to store plane data dictionaries
plane_data_list = []

# Iterate over the plane data and create dictionaries
for i, data in enumerate(data_list):
    if isinstance(data, rg.Plane):
        plane_dict = {
            'Origin': [data.OriginX, data.OriginY, data.OriginZ],
            'XAxis': [data.XAxis.X, data.XAxis.Y, data.XAxis.Z],
            'YAxis': [data.YAxis.X, data.YAxis.Y, data.YAxis.Z],
            'ZAxis': [data.ZAxis.X, data.ZAxis.Y, data.ZAxis.Z]
        }
        plane_data_list.append(plane_dict)

# Convert the list of dictionaries to a JSON string
all_plane_data_json = json.dumps(plane_data_list)

try:
    # Update the database with the concatenated plane data
    c.execute('''
        UPDATE {} 
        SET {} = ?
        WHERE rowid = 1
    '''.format(table_name, column_name), (all_plane_data_json,))
    print("Row updated successfully.")
except sqlite3.Error as e:
    print("Error updating row: {}".format(e))

# Commit changes and close the connection
conn.commit()
conn.close()
a = Intermediate_PLNS`


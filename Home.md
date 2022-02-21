Welcome to the openSCAD wiki!

**Brief explanation of the functions in dependencies.scad:**

function prism(sec,path):

2 arguments are taken:
sec: section is a 2d section which needs to be extruded
path: path is a 2d path in which shape the above section should be extruded

e.g. 
sec can be a circle. command for making a circle with radius 60: 

sec=cir(60);

path can be like the shown below.
command for making this path: 

path= cr(pts1([ [5,0],[-5,0,5],[-3,40,5],[-10,0] ]),10);

<img width="200" alt="Screenshot 2022-02-21 at 8 18 05 AM" src="https://user-images.githubusercontent.com/55306937/154881001-95dae76a-fee9-4412-903a-9dbff8d24b93.png">

with following command the prism like shown below can be created:

swp(prism(sec,path));

<img width="200" alt="Screenshot 2022-02-21 at 8 24 33 AM" src="https://user-images.githubusercontent.com/55306937/154881551-f3e664c2-592b-4f23-8ea7-24ed2355fd83.png">

complete code for creating the above prism:

include<dependencies.scad>
            
sec=cir(60,s=72);

path=cr(pts1([ [5,0],[-5,0,5],[-3,40,5],[-10,0] ]),10);

swp(prism(sec,path));


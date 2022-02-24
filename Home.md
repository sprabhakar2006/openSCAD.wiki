Welcome to the openSCAD wiki!

**Brief explanation of the functions in dependencies.scad:**

**function prism(sec,path,m_points):**

3 arguments are taken:

sec: section is a 2d section which needs to be sculpted

path: path is a 2d path in which shape the above section should be sculpted

m_points: multiple points on the section along the path e.g. if the section is a long line and we need to divide the line in to 5 segments, m_points can be defined as 5. In case not required, leave this option undefined.

e.g. 

sec can be a circle. command for making a circle with radius 60: 

sec=cir(60);

path can be like the shown below.

command for making this path: 

path= cr(pts1([ [5,0],[-5,0,5],[-3,40,5],[-10,0] ]),10);

<img width="200" alt="Screenshot 2022-02-21 at 8 18 05 AM" src="https://user-images.githubusercontent.com/55306937/154881001-95dae76a-fee9-4412-903a-9dbff8d24b93.png"> p_lineo(path,.5);

with following command the prism like shown below can be created:

swp(prism(sec,path));

<img width="200" alt="Screenshot 2022-02-21 at 8 24 33 AM" src="https://user-images.githubusercontent.com/55306937/154881551-f3e664c2-592b-4f23-8ea7-24ed2355fd83.png">

complete code for creating the above prism:

include<dependencies.scad>
            
sec=cir(60,s=72);

path=cr(pts1([ [5,0],[-5,0,5],[-3,40,5],[-10,0] ]),10);

swp(prism(sec,path));


**module surf_extrude(sec,path,t)**

sec: a 2d line in x-y plane

path: 3d path

t: thickness (- value means thickness towards -z direction)

e.g.

a sine wave can be drawn with following code:

line=[for(i=[-20:20])[i,sin(i*36)] ];

<img width="200" alt="Screenshot 2022-02-21 at 8 53 23 AM" src="https://user-images.githubusercontent.com/55306937/154884012-5e3d0f9b-ec8b-4d6d-baab-fd4df8a53fab.png"> p_lineo(line,.5);

3d path can be drawn with following code:

path=cytz(cr(pts1([ [0,0],[50,10,100],[50,-5] ]),10));


<img width="200" alt="Screenshot 2022-02-21 at 8 56 43 AM" src="https://user-images.githubusercontent.com/55306937/154884308-4db5f6c5-7775-4cd8-86fa-e2cd278b9599.png"> p_lineo(path,.5);

following command creates prism like shown below:

surf_extrude(line,path,-1);

<img width="200" alt="Screenshot 2022-02-21 at 9 03 27 AM" src="https://user-images.githubusercontent.com/55306937/154884894-30ab0bc2-6051-4ec8-a814-ab74c42cf365.png">

similarly function surf_extrude(sec,path) has no visualisation and thickness, it is only used for finding the intersection points with the surface produced

complete code:

include<dependencies.scad>
            
line=[for(i=[-20:20])[i,sin(i*36)]];

path=cytz(cr(pts1([ [0,0],[50,10,100],[50,-5] ]),10));

surf_extrude(line,path,-1);


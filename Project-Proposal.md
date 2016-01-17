#Project Proposal Project Title: 3D Motion Generator

###CMPUT 496 W16
###Date: 2016/1/10-2016/4/7
###Project Group Name: XXBG
###Group Members: XuPing Fang, Xiaocong Zhou, Bicheng Yan

####• Project Summary
######1.) Project Background:
A lot of applications require large quantities of natural looking motion. Currently, motion generation falls into three main categories corresponding to three categories of animation methods:

1.	Geometric-based animation: performance animation, shape transformation, parametric key-frame animation. Animated objects are locally controlled. Methods are normally driven by geometric data. Most 2D animations are geometric-based animation.
2.	Physically-based animation: The motion is obtained by the dynamic equations of motion relating the forces, torques, constraints and mass distribution for the objects. As trajectories and velocities are obtained by solving the equations. Motion capture, and motion simulation are two typical physically-based methods.

3.	Behavioral animation: animation is performed at a task level or the animated objects can obtain suitable motions based on given factors automatically. In another word, the animated objects can be considered as autonomous creatures. This type of motion generation is what our group aim at.

Unfortunately, a lot of expertise is required to generate natural looking motions, even when proper physical modelling is applied to the character. A common solution to this problem is to capture motion data, and then derive a reconstructed skeleton model. However, capturing data suffers from two main issues. First, it is an expensive process. Second, it requires a lot of effort to generate data that fits application constraints. Automatic motion data generation addresses these problems by creating transitions between sample poses. The goal is to synthesize natural looking motion data that meets several constraints.
#####2.) Project Objectives
######• Objective 1:
The motion generator can generate smooth transitions between any two random poses automatically.
######• Objective 2:
The motion generator will be able to adjust generated motions to give continuous and natural looking motions.
######• Objective 3:
The motion generator can animate the skeleton automatically through three steps: determining categories of given poses; selecting suitable intermediate motions from motion database to form a motion sequence; applying objective 1 and 2 to merge whole motion sequence and generate natural looking animations.
######• Objective 4 (optional):
The motion generator allows customization by running script-like programming that specifies the goal of the motion.

####• Project Methodology
######1.) The Project Approach Summary
The first two goals are to synthesize smooth and natural looking motion data that meets several constraints. We plan on achieving that by performing two steps: first, based on natural motion data from the motion library (CMU), basic motion tracks will be generated automatically by the mathematical method (SLERP) for each joint in BVH file. Simultaneously, anatomical joint limits (degree of freedom, DOF) will be applied on the generated motions to guarantee natural looking. Then, we plan to build a motion database, motion selector which can select appropriate motions from database and set the selected motion in right frames.
######2.) Work Breakdown and Task Time Estimates

| Task        | Time requered           | Member 1  | Member 2  | Member 3  |
| ------------- |:-------------:| -----:| -----:| -----:|
| Implement SLERP     | 1 week | Bicheng | Xiaocong| |
| Apply Joint Limits on BVH file      | 1.5 weeks      |   Xuping | | |
| Literature Review      | 1.5 weeks      |   Xiaocong | | |
| Combine Task 1 & Task 2 (include partial report) | 3 days     |    Bicheng | Xiaocong | Xuping |
| Motion Database | 1 week     | Xuping  | | |
| Motion Selector | 4-6 weeks     |    Xuping | Xiaocong | Bicheng |
| Combine all parts | 1 week      |  Xuping | Bicheng| Xiaocong|

######3.) Project Deliverables This project will be posted on github: https://github.com/CMPUT496W16Project/ProjectCodes

######4.) References
***
• Rose, Charles, et al. "Efficient generation of motion transitions using spacetime constraints." Proceedings of the 23rd annual conference on Computer graphics and interactive techniques. ACM, 1996. [NEW CITATION - Needs formatting (This one is the closests to our problem)]
***
• Arikan, Okan, and David A. Forsyth. "Interactive motion generation from examples." ACM Transactions on Graphics (TOG). Vol. 21. No. 3. ACM, 2002. [NEW CITATION - Needs formatting (Also important)]
***
• Witkin, Andrew, and Zoran Popovic. "Motion warping." Proceedings of the 22nd annual conference on Computer graphics and interactive techniques. ACM, 1995. [NEW CITATION - Needs formatting]
***
• Gleicher, Michael. "Motion editing with spacetime constraints." Proceedings of the 1997 symposium on Interactive 3D graphics. ACM, 1997. [NEW CITATION - Needs formatting]
***
• J. Kang, B. Badi, Y. Zhao and D. K. Wright. "Human Motion Modeling and Simulation by Anatomical Approach" School of Engineering and Design, Brunel University http://www.brunel.ac.uk/about/acad/sed/sedstaff/design/JinshengKang/
***
• Masahiro Mori. "The Uncanny Valley" Energy, 7(4), pp. 33-35, 1970. Translated by Karl F. MacDorman and Takashi Minato
***
• Min Je Park, Min Gyu Choi, Sung Yong Shin. "Human motion reconstruction from inter-frame feature correspondences of a single video stream using a motion library" Proceedings of the 2002 ACM SIGGRAPH/Eurographics symposium on Computer animation Pages 113-120, ISBN:1-58113-573-4.
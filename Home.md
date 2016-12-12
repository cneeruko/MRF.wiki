Welcome to the MRF wiki!

Objectives for the week 

**09/19/2016 - 09/26/2016 **

1) Read about MRF (Markov Random Fields)

2) Paper sent by Karthik

3) Non- Parametric Belief Propagation - 2003

--> Have done a small demo example for MRF message passing - 3*3 lattice with color intensities from 0 to 1. 
                                                             States = [0,1]:

**09/26/2016 - 10/03/2016 **

1) Implemented a background-foreground segmentation using MRF 
    (Needs modifications)

2) Problem statement Formulation:
    Input : Point cloud
    Output: Scene Graph

    Step 1: Obtain sets of bounding boxes for the objects in the scene

    Step 2: Obtain best combination of bounding boxes (Motivation: loose-limb model)
            In Loose-limb model, the expected structure is known. Here we do not know the structure.
            a) For obtaining best combination of bounding boxes, we need knowledge of the structure(scene    
               graph)
            b) For obtaining scene graph, we need the best combination of bounding boxes as prior
            Chicken-and-egg Problem

    Step 3: Use physics simulations to eliminate few combinations and bolster others

    step 4: Assuming we already have the best combination of bounding boxes, 
            Define the problem of obtaining scene graph to fit the model: Only 2 objects in the scene
            Nodes: Each bounding box
            states :[Non-leaf node;
                     Leaf node]
            Pair_potentials: [0.01 0.5;
                               0.5 0.6]
            Obtain Node potentials from the observation

10/03/2016 - 10/10/2016:

Reformulation of the Problem: 


Scenario : Two objects A and B in the scene
Goal: Obtain best combination of bounding boxes

    States : [All possible available bounding boxes of object A and object B]

    Nodes: xA and xB

    Node Potentials -- Correction: Uniform node potentials.  %Needs use of domain knowledge to assign each node to each state with some probability 
 
    Pair_potentials --  Using physics simulation / something nice

Also, pose information of the bounding boxes

Do not have to treat like chicken-egg problem.
Can do serially.
Obtain scene graph from the pose information of best-obtained combination of bounding boxes.

Idea 1: Represent the bounding boxes as nodes in a graph (Fully connected) and get scores. try to find a minimum spanning tree or maximum spanning tree.

* 10/17/2016 -- Fall break

* 10/24/2016:

   1) Prepared a presentation on MRF as suggested by chad

   2) Have finalized an exhaustive list of conditions to assign Binary potentials

* 10/31/2016 

   1) Implemented the conditions and tried working out the scene estimation.

   2) Changed the conditions to those suggested by chad.

   3) I am able to get the ground truth bounding box from among the possible state space. 

      But I do think, the function defining the potentials is not robust.

   4) check out the Matlab tutorial on the implementation

# ** 11/07/2016 **

   1) System working for 3 bounding boxes

   2) System working for a random system of three bounding boxes.

   3) Added CRF content to MRF ppt - Differences and tradeoffs

New update:

** 12/12/2016 **
    
    Chad Proposes - not to use the 2D bounding boxes
    But to use the heat map directly to get the unary and do partial filter fitting to get the binary potentials  
    of the potential bounding boxes.
 
    Zhen can do particle filter fitting of the object inside the bounding box.
    Talk with Zheming about the functionality of the neural net.








            
            
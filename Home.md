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
            b) For obtaining scene graph, we need best combination of bounding boxes as prior
            Chicken-and-egg Problem

    Step 3: Use physics simulations to eliminate few combinations and bolster others

    step 4: Assuming we already have a best combination of bounding boxes, 
            Define the problem of obtaining scene graph to fit the model: Only 2 objects in the scene
            Nodes: Each bounding box
            states :[Non-leaf node;
                     Leaf node]
            Pair_potentials: [0.01 0.5;
                               0.5 0.6]
            Obtain Node potentials from the observation
            
            


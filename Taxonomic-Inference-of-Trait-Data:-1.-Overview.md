Many traits are phylogenetically conserved, i.e., they show little variation within certain clades of organisms. Using the scientific literature to identify traits that are shared by an entire genus, family, order, etc., we can efficiently produce large scale trait data sets by “painting” conserved trait values on the branches of the tree of life. Taxonomic inference thus allows us to achieve trait coverage for many species even in the absence of explicit literature references at the species level.

In the EOL information architecture, branchpainting is achieved by a 3-step process:
1. Create a trait data set indicating the basal nodes of the branches to be painted (“start nodes”) and any descendant branches that should be excluded from the propagation of trait values across a given branch (“stop nodes”). 
1. Harvest and publish the trait data set. Only the basal node of each branch will receive a trait value in this step. 
1. Run the branchpainting script for the harvested resource in order to propagate trait data from each start node to its descendants, excluding branches marked as stop nodes.

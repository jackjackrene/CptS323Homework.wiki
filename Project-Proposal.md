Jacqueline Wilkes

CptS 323

03/03/15

Personal Project Proposal

	For my personal project, I want to implement a way to determine the best strategy to calculate phi and theta for the missile launcher. Depending on the data received by the target file, the program will need to know how to detect enemy targets and fire. 

The design pattern I propose to use is the strategy method. Strategy method will determine with use of a simple algorithm which strategy is best to use in the given situation. The strategies I see needing to be addressed currently are: using the rectangular coordinates from the target file or using the image from the camera to detect targets.

The calculations for the rectangular to spherical coordinates strategy are simple and are implemented when the target files gives valid coordinate values. The calculations will also account for initial velocity and arcing due to gravity.

For the target detection on the camera, I want to implement a hough transform algorithm to detect the targets in the camera image, as well as the missiles as they are fired. A version of the hough transform is called the Hough circle transform, which will be used to detect the circular shape of the targets. Based on the sizes of these circles and the position on the screen I can then calculate the rectangular coordinates for the target. 

Since phi and theta will also rely on the initial velocity of the missile launcher, I hope to implement a use for the camera to detect changes in speed or to account for missed targets to increment the initial velocity. However, this design will be implemented later after the target detection is completed. 
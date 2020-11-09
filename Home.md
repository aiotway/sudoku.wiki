Welcome to the sudoku wiki!

1. Open cv to detect and extract sudoku object form video stream: (Reference to murtazahassan 's project) For sudoku solver
Apply many filters to get the frame with the best features and then find the big contour (sudoku)
![Sudoku extract](file:///home/thanh/Desktop/Opencv%20Sudoku%20Overview.png)

2.Using digit classification: apply CNN with TensorFlow and Keras framework
Use model.predict to classify sudoku's digit images into classes. We get array of digits and result.
Data sets: http://www.ee.surrey.ac.uk/CVSSP/demos/chars74k/

[digit classification](https://github.com/murtazahassan/Digits-Classification)

3.Apply Algorithm to solve sudoku
* The Algorithm base on Constraint Propagation algorithm and Search algorithm to solve sudoku problem. It is faster than backtrack algorithm due to apply constraint and then search by priority.
* Throw timeout exception when the Algorithm solved too long (In case of Filters at step 1 and digit classification at step 2 work incorrect)
[ Solving Every Sudoku Puzzle - Peter Norvig](https://norvig.com/sudoku.html)

4.Hold the resolved result and add as a cover layer on the frame. Only re-processing if we don't see sudoku contours at a certain time to optimize the performance.

Note: It should apply multi-threads to enhance the performance
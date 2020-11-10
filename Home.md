Welcome to the sudoku wiki!

# **Requirement**
In Pycharm, add to Python interceptor:
* TensorFlow
* Keras
* scikit-learn (handle data set)
* h5py ( build model)
* opencv
* numpy

# **Content**

1. Open cv to detect and extract sudoku object form video stream: (Reference to murtazahassan 's project) For sudoku solver
Preprocessing by apply many filters to get the frame with the best features and then find the big contour (sudoku)
* Grayscale
* Gaussian blur
* HSV

2.Using digit classification: apply CNN with TensorFlow and Keras framework
Use model.predict to classify sudoku's digit images into classes. We get an array of digits and results.
Data sets: http://www.ee.surrey.ac.uk/CVSSP/demos/chars74k/

Source code: [digit classification](https://github.com/murtazahassan/Digits-Classification)
* Data augmentation with imagedatagenerator (keras). Increasing data set examples by customizing images

3.Apply Algorithm to solve sudoku
* The Algorithm base on Constraint Propagation algorithm and Search algorithm to solve the sudoku problem. It is faster than the backtrack algorithm due to apply constraint and then search by priority.
* Throw timeout exception when the Algorithm solved too long (In case of Filters at step 1 and digit classification at step 2 work incorrect)
[ Solving Every Sudoku Puzzle - Peter Norvig](https://norvig.com/sudoku.html)

4.Hold the resolved result and add as a cover layer on the frame. Only re-processing if we don't see sudoku contours at a certain time to optimize the performance.

Note: It should apply multi-threads to enhance the performance